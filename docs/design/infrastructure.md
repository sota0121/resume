# インフラ設計 — SOTA Lab

- 作成日: 2026-12-18
- 状態: 現行構成と将来方針
- 対象: sota-lab.com および関連サービス

## 1. 背景・目的

DNS管理をCloudflareに集約し、新規開発はCloudflareを主軸とする。一方、既存の個人サイトはVercelで運用し、Next.jsやVercelの開発・運用経験を維持する。不要な二重Reverse Proxyを避け、障害切り分けと変更管理を容易にする。

## 2. 現行構成（As-Is）

![現行構成](figures/current.svg)

| 対象 | DNS管理 | Proxy | Hosting / 認証 |
| --- | --- | --- | --- |
| www.sota-lab.com | Cloudflare | DNS only | Vercel / 公開個人サイト |
| sota-lab.com (apex) | Cloudflare | Vercel向けならDNS only | wwwへの転送設定は要確認 |
| lab-notes.sota-lab.com | Cloudflare | Proxied | Workers / Access（メールOTP、Cloudflare ID認証を追加） |
| dev-rakubuy | Cloudflare | 個別設定要確認 | 開発環境（詳細未確認） |

DNS onlyではCloudflareは権威DNSとして機能し、HTTP通信・TLS終端・CDN・WAFはVercel側が担当する。Workers側ではCloudflareがHTTP通信を処理する。DNSとHTTPの経路は別である。

現行構成は2026-12-18の利用者申告に基づく。DNSの具体的な値、apexの転送先、SSL/TLS mode、Accessの適用範囲、復旧後のHTTP応答は未検証。

## 3. 設計選択肢

### A. Cloudflare・Vercel併用（現行・採用方針）

![併用](figures/pattern-a.svg)

DNSはCloudflareに集約し、各ホスティングのEdgeに直接接続する。VercelはDNS only、WorkersはProxied。二重CDNを回避し、Vercelのネイティブ機能やNext.jsの学習機会を維持する。セキュリティ設定は各基盤で管理する。

### B. Cloudflare完全統合

![完全統合](figures/pattern-b.svg)

DNS、CDN、WAF、Access、TLS、Compute、StorageをCloudflareに集約する。静的サイトならWorkers Static Assets、動的Next.jsなら対応アダプター等を検討する。運用の統一が利点だが、移行・互換性検証が必要でベンダー依存が増す。resumeのビルド構成は未精査であり工数は未評価。

### C. Cloudflareを共通Reverse Proxyとする

![共通Proxy](figures/pattern-c.svg)

Cloudflareを全HTTP通信のIngressにし、Vercelを外部オリジンとして利用する。WAFやAccessの統一が可能だが、VercelのEdgeとの二重CDN、キャッシュ、TLS、クライアントIP伝達、証明書更新、オリジン迂回防止などの設計が必要。VercelのVerified Proxy等の対応条件も確認する。明確な要件がない限り採用しない。

| 評価 | A | B | C |
| --- | --- | --- | --- |
| DNS一元化 | ◎ | ◎ | ◎ |
| HTTPセキュリティ一元化 | △ | ◎ | ◎（迂回防止が前提） |
| 運用・切り分け | ○ | ◎ | △ |
| 技術学習の幅 | ◎ | ○ | ○ |
| 既存サイト移行コスト | なし | あり | 小〜中 |
| ベンダー依存分散 | ○ | △ | △ |

## 4. 障害記録と推定メカニズム

過去にCloudflare ProxyをONにすると個人サイトへアクセスできなくなる事象があり、DNS onlyで運用していた。dev-rakubuy追加時のSSL/TLS設定作業に伴い個人サイトのProxyを再度ONにした後、ERR_TOO_MANY_REDIRECTSが発生。2026-12-18にVercel向け設定をDNS onlyへ戻した（利用者申告）。

![リダイレクトループ](figures/redirect-loop.svg)

Flexible SSL/TLSの場合、Browser→CloudflareはHTTPS、Cloudflare→VercelはHTTPとなり、VercelがHTTPSへのリダイレクトを返すと同じ処理が繰り返される。これは有力な仮説であり、実際のmodeやLocationヘッダーは未確認。www/apexの転送競合やAccess認証ループも別の候補。Accessの認証方法追加自体は、適用ホストが分離されDNS onlyであれば通常影響しない。

### 切り分け・復旧

```bash
dig www.sota-lab.com CNAME
dig www.sota-lab.com A
curl -IL --max-redirs 10 https://www.sota-lab.com/
curl -IL --max-redirs 10 https://sota-lab.com/
```

Locationが同一URLならTLS/転送設定、wwwとapexの往復ならcanonical redirect、cloudflareaccess.comや/cdn-cgi/access/ならAccessを調査する。DNS onlyへ戻し、両URLの応答と証明書、Workers側への影響を確認する。ゾーン全体の設定は安易に変更しない。

## 5. 将来方針（To-Be）

![将来方針](figures/strategy.svg)

CloudflareをPrimary Platform、VercelをSecondary Platformとする。新規サービスはWorkers、D1、KV、R2、Access等を要件に応じて採用。Vercelは個人サイトとNext.jsの技術検証に維持する。完全移行は運用上のメリットが明確になった時点で再評価する。

## 6. 運用原則

- DNS管理はCloudflareに統一する。
- Vercel向けレコードは原則DNS only。DNS値はVercelのDomains設定に従う。
- 外部オリジンをProxyする場合は証明書を検証できるFull (strict)を原則とし、既存サービスへの影響を確認する。
- Access Applicationは対象hostnameを明示し、不要なWildcardを避ける。
- CDNやReverse Proxyの多重化は要件がある場合のみ採用する。
- DNS、SSL/TLS、Access等はTerraform、Workers設定はWrangler等で段階的にコード管理する（現時点では導入提案）。
- 変更前後に対象ホストと関連ホストの疎通・TLS・認証を検証し、変更履歴とロールバック手順を残す。

## 7. 参考資料

- [Cloudflare Proxy status](https://developers.cloudflare.com/dns/proxy-status/)
- [Cloudflare redirect loop troubleshooting](https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/)
- [Vercel reverse proxy](https://vercel.com/docs/security/reverse-proxy)
- [Workers Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
