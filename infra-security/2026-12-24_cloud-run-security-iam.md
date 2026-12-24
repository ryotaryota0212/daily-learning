# Cloud Run のセキュリティ設定・IAM・サービス間認証

## 概要
- Cloud Run は「デプロイして終わり」になりがちだが、公開範囲・実行SA・サービス間認証の3点を誤ると、全データへの横移動を許す。
- 設計の本質は「誰が（Identity）・何に（Resource）・どこから（Network）」を最小に絞ること。
- FastAPI + Neon + Firebase Auth 構成では、「エンドユーザー認証（Firebase）」と「サービス間認証（IAM）」を分けて考えるのが肝。

## 仕組みの要点
- **呼び出し権限**: `roles/run.invoker` を持つ主体だけが呼べる。`allUsers` に付与＝公開。
- **実行SA**: コンテナが使うID。デフォルトのCompute SAは権限過大（Editor）なのでサービスごとに専用SAを作る。
- **サービス間認証**: 呼び出し側が OIDC IDトークン（audience=呼び出し先URL）を取得し `Authorization: Bearer` で送る。呼び出される側はIAMが検証する。
- **Ingress**: `all` / `internal` / `internal-and-cloud-load-balancing`。内部サービスは `internal`。
- **シークレット**: Secret Manager をマウント/環境変数参照。イメージや環境変数平文に入れない。
- **Neon接続**: 接続文字列は Secret Manager、SSL必須（`sslmode=require`）、DBロールは最小権限。
- **Firebase IDトークン**: アプリ層で `verify_id_token` を必ず実施（IAMとは別レイヤー）。

## アンチパターン vs 正しい設計
| アンチパターン | 正しい設計 |
|---|---|
| デフォルトCompute SAで全サービス稼働 | サービス別SA＋必要ロールのみ付与 |
| 内部APIに `--allow-unauthenticated` | `--no-allow-unauthenticated` ＋ invoker をSA単位で付与 |
| 共有APIキーをヘッダで固定送信 | OIDC IDトークン（短命・audience検証） |
| DB URLを環境変数に平文 | Secret Manager ＋ `--set-secrets` |
| 全サービス `ingress=all` | 内部は `internal`、公開はLB(+Cloud Armor)経由 |
| Firebaseトークン未検証でuidをヘッダから信用 | サーバ側で署名・exp・aud検証 |

## コード/設計例
```bash
# 専用SA作成と最小権限
gcloud iam service-accounts create api-sa
gcloud run deploy api --service-account api-sa@PROJ.iam.gserviceaccount.com \
  --no-allow-unauthenticated --ingress internal \
  --set-secrets DATABASE_URL=neon-url:latest
# worker→api の呼び出しのみ許可
gcloud run services add-iam-policy-binding api \
  --member serviceAccount:worker-sa@PROJ.iam.gserviceaccount.com \
  --role roles/run.invoker
```
```python
# 呼び出し側: IDトークンで認証
import google.auth.transport.requests, google.oauth2.id_token as t
tok = t.fetch_id_token(google.auth.transport.requests.Request(), API_URL)
httpx.get(f"{API_URL}/jobs", headers={"Authorization": f"Bearer {tok}"})
```

## トレードオフ
- `internal` ingress は安全だが、外部SaaSのWebhook受信には別の公開エンドポイントが必要。
- サービス別SAは管理コスト増。Terraform等でコード化して吸収する。
- LB＋Cloud Armor はWAF/レート制限が使える反面、固定費と構成の複雑さが増える。
- min-instances を上げると콜드スタートが減るが常時課金。セキュリティ更新は再デプロイで反映される点も考慮。

## チェックリスト
- [ ] サービスごとに専用SAで、Editor等の広いロールを外した
- [ ] 内部サービスは未認証アクセス不可＋ingress制限済み
- [ ] サービス間は OIDC IDトークン（audience指定）で認証している
- [ ] シークレットは Secret Manager、リビジョンごとにバージョン固定/ローテ手順あり
- [ ] Firebase IDトークンをサーバ側で検証し、uidをDBクエリ/RLSに反映している
