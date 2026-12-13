# ALB廃止とCloudFront導入

## 背景・目的

2026年11月請求 $44.45 のうち ELB $17.57、パブリックIPv4（VPC項目）$14.40 が固定費として大半を占めている。
ALB をやめて CloudFront → EC2 直結にし、ALB本体と ALB が持つパブリックIPv4（AZごとに1つ、計2つ）の課金をなくす。

- 削減見込み: ALB 約 $17.57 + IPv4 2個 約 $7.30 ≈ 月 $25
- CloudFront は常時無料枠（月1TB転送・1,000万リクエスト）の範囲に収まる想定

## 現状（infra/terraform より）

- DNS は Cloudflare。`v-karaoke.com` と `backend.v-karaoke.com` を ALB に CNAME
- ALB で TLS 終端（ACM 証明書は ap-northeast-1、`v-karaoke.com` + `*.v-karaoke.com`）
- ホスト名で振り分け
  - `v-karaoke.com` → EC2:80（Next.js、全ページSSR）
  - `backend.v-karaoke.com` → EC2:8080（Go/Gin）
- EC2 は t3a.micro、自動割り当てのパブリックIP（Elastic IP ではない）
- DB は EC2 上の Docker の MySQL（RDS は停止中）

## 変更後の構成

```txt
v-karaoke.com         → CloudFront(フロント用) → EC2:80   (HTTP)
backend.v-karaoke.com → CloudFront(API用)      → EC2:8080 (HTTP)
```

- ディストリビューションはホスト名ごとに2つ（オリジンのポートが違うため。1つにまとめるとCloudFront Functionsでの振り分けが要る）
- キャッシュポリシー: 両方 `CachingDisabled`（SSRとCookie認証のため）。オリジンリクエストポリシー: `AllViewerExceptHostHeader`（Cookie・クエリ・ヘッダーを全部転送）
- ビューワープロトコル: `redirect-to-https`（今の ALB の HTTP:80 リスナーの代わり）
- 証明書: CloudFront は us-east-1 の ACM 証明書しか使えないため新規発行（Cloudflare で DNS 検証）
- オリジンのドメイン: EC2 のパブリックDNS名。停止/起動でIPが変わると切れるので Elastic IP を付ける（付けている間の課金は今の自動割り当てIPと同額で、増えない）

## 変更スコープ

- `infra/terraform/`
  - 追加: `cloudfront.tf`（ディストリビューション2つ）、`acm_us_east_1.tf`（us-east-1 プロバイダと証明書）、`eip.tf`
  - 変更: `security_group.tf`（EC2 の 80/8080 を CloudFront のマネージドプレフィックスリストからのみ許可）、`outputs.tf`
  - 削除（切り替え確認後）: `alb.tf`、ALB用セキュリティグループ
- アプリのコード変更: 不要（ドメインが変わらないので CORS・Cookie の Domain はそのまま）

## 実装ステップ

1. Cloudflare の `v-karaoke.com` / `backend.v-karaoke.com` レコードの TTL を短くしておく
2. Terraform: us-east-1 で ACM 証明書を作成 → 出力された検証用 CNAME を Cloudflare に登録（手作業）→ 発行完了を待つ
3. Terraform: Elastic IP、CloudFront 2つ、セキュリティグループのルール追加を apply（この時点では ALB も生きている）
4. `xxxx.cloudfront.net` のドメインで動作確認（トップ表示、ログイン、作成・編集・削除）
5. Cloudflare の CNAME を ALB から CloudFront に切り替える（プロキシは「DNS only」＝グレー雲）
6. 本番ドメインで同じ動作確認 → 数日様子を見る
7. Terraform: ALB・ターゲットグループ・リスナー・ALB用セキュリティグループと、EC2 の「ALB から」のルールを削除
8. 翌月請求で ELB が消え、IPv4 が減っていることを確認（Public IP Insights で個数も確認）

## 完了条件

- [ ] `v-karaoke.com` / `backend.v-karaoke.com` が CloudFront 経由で動く（ログイン・CRUD 含む）
- [ ] `http://` でアクセスすると `https://` にリダイレクトされる
- [ ] EC2 の 80/8080 に CloudFront 以外から直接つながらない
- [ ] ALB が削除されている
- [ ] 構成図（`architecture_figure/latest/AWS構成図.drawio`）を更新

## 注意事項

- **CloudFront → EC2 は暗号化されない（HTTP）**。今は ALB → EC2 が VPC 内の HTTP だったが、変更後はエッジから EC2 までインターネットを平文で通る。パスワードや認証Cookieが乗る区間なので、許容するか、EC2側でTLSを受ける（または CloudFront VPC オリジン）かを判断する
- セキュリティグループのプレフィックスリスト参照は、ルール1つでもリストの最大エントリ数（CloudFront は55前後）として数えられる。SG のインバウンドルール上限は既定で60なので、80 と 8080 を同じ SG に書くと上限を超える。**ポートごとに SG を分ける**
- `security_group.tf` は `lifecycle { ignore_changes = [ingress, egress] }` になっていて、インラインの ingress を書き換えても Terraform が反映しない。追加するルールは `aws_vpc_security_group_ingress_rule` を別リソースで書く
- プレフィックスリストだけだと「他人の CloudFront」からも EC2 に届く。厳密にするならカスタムヘッダー（秘密の値）をオリジンに付けてアプリ側で検証する（今回はスコープ外）
- Cloudflare 側をプロキシ（オレンジ雲）にすると Cloudflare → CloudFront の二重構成になるので DNS only にする
- Elastic IP を付けると EC2 のパブリックIPが変わる。SSH の接続先やメモに古いIPがあれば更新する
