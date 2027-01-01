# Cloud Run のセキュリティ設定・IAM・サービス間認証

## 概要
- Cloud Run は「デプロイ＝公開」になりやすく、設定ミスが即インターネット露出につながる。
- 守るべき層は3つ：①誰が呼べるか（IAM）②サービスが何をできるか（サービスアカウント権限）③秘密情報の置き場所。
- 「動くこと」より「侵害されても被害が限定される構成」を設計するのが重要。

## 仕組みの要点
- **Invoker IAM**：`roles/run.invoker` を持つ主体だけが呼べる。`allUsers` 付与＝公開。
- **Ingress設定**：`all` / `internal` / `internal-and-cloud-load-balancing`。
- **サービスアカウント（SA）**：サービスごとに専用SAを割当て、最小権限のロールのみ付与。
- **サービス間認証**：呼び出し元SAが Google署名のIDトークン（audience＝呼出先URL）を取得し、`Authorization: Bearer` で送る。Cloud Run側が自動検証。
- **エンドユーザー認証**：Firebase Auth のIDトークンはアプリ側（FastAPI）で検証する。Invoker IAMとは別レイヤー。
- **Secret Manager**：環境変数／ボリュームとしてマウント。バージョン固定とアクセスSA限定。
- **Neon接続**：接続文字列はSecret Managerに置き、イメージやリポジトリに含めない。

## アンチパターン vs 正しい設計
| アンチパターン | 正しい設計 |
|---|---|
| Default Compute SA（Editor権限）を流用 | サービス専用SA＋必要ロールのみ |
| 内部APIに `--allow-unauthenticated` | `--no-allow-unauthenticated`＋呼出元SAにinvokerのみ付与 |
| 共有APIキーをヘッダーで受け渡し | IDトークン（短命・audience検証） |
| `.env` をイメージに同梱 | Secret Manager参照 |
| 全サービスが `ingress=all` | 内部用は `internal`、公開はLB＋Cloud Armor経由 |

## コード/設計例
```bash
# 専用SAで非公開デプロイ
gcloud run deploy api --image $IMG \
  --service-account api-sa@$PROJ.iam.gserviceaccount.com \
  --no-allow-unauthenticated --ingress internal \
  --set-secrets DATABASE_URL=neon-url:latest
```
```python
# FastAPI: 呼出元サービスがIDトークン付きで内部APIを呼ぶ
import google.auth.transport.requests, google.oauth2.id_token as idt
def call_internal(url, path):
    tok = idt.fetch_id_token(google.auth.transport.requests.Request(), url)
    return httpx.get(url + path, headers={"Authorization": f"Bearer {tok}"})
```

## トレードオフ
- `internal` ingress は安全だが、ローカル開発・外部Webhook受信が難しくなる（Webhook用の薄い公開サービスを分離して対処）。
- サービスごとのSA分割は運用負荷が増えるが、侵害時の影響範囲（blast radius）を縮小できる。
- Cloud Armor/LB 追加は費用と構成複雑度が増える。小規模なら Cloudflare を前段に置く選択もある。
- Secret を `latest` 参照にすると更新が楽だが、ロールバック再現性が下がる。本番はバージョン固定が無難。

## チェックリスト
- [ ] Default Compute SA を使っていないか（サービス専用SA）
- [ ] 内部サービスは認証必須・ingress制限か
- [ ] サービス間はIDトークン＋audience検証か
- [ ] 秘密情報は Secret Manager 経由か
- [ ] Firebase IDトークン検証（署名・exp・aud）をアプリ側で実装しているか
