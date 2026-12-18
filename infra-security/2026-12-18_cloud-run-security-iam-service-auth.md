# Cloud Run のセキュリティ設定・IAM・サービス間認証

## 概要
- Cloud Run は「デプロイは簡単、安全な設定は自分で決める」基盤。デフォルトのままだと権限過大・公開過多になりやすい。
- 侵害時の被害範囲（blast radius）は、サービスアカウントの権限と到達可能なネットワークでほぼ決まる。
- 「動く構成」ではなく「最小権限で壊れにくい構成」を選べることが設計力。

## 仕組みの要点
- **Ingress制御**: `all` / `internal` / `internal-and-cloud-load-balancing`。公開APIはLB(+Cloudflare/Cloud Armor)経由に絞れる。
- **起動権限 (`roles/run.invoker`)**: 未認証公開は `allUsers` に付与した場合のみ。内部サービスは付与しない。
- **サービスアカウント(SA)**: サービスごとに専用SAを作る。デフォルトのCompute SA(Editor権限)は使わない。
- **サービス間認証**: 呼び出し元SAがIDトークン(OIDC)を取得し `Authorization: Bearer` で送る。受け側はCloud Runが署名・audience検証を実施。
- **シークレット**: Secret Managerを環境変数/ボリュームとしてマウント。イメージやリポジトリに含めない。
- **エンドユーザー認証**: Firebase Authの IDトークンはアプリ層(FastAPI)で検証。IAMとは別レイヤー。
- **Direct VPC egress / VPC connector**: Neonなど外部DBへはTLS必須、送信元IP固定が必要ならCloud NAT。

## アンチパターン vs 正しい設計
| アンチパターン | 正しい設計 |
|---|---|
| `--allow-unauthenticated` を全サービスに付ける | 公開は入口のAPIのみ。内部は invoker をSA単位で付与 |
| デフォルトSA(Editor)で動かす | サービス別SA + 必要ロールのみ(例: secretAccessor) |
| 内部URLをAPIキーだけで保護 | OIDC IDトークン + audience検証 |
| SAキーJSONを発行して配布 | Workload Identity / メタデータサーバー経由(キーレス) |
| `latest` タグでデプロイ | イメージdigest固定 + Artifact Registryの脆弱性スキャン |

## コード/設計例
```bash
# 専用SAと最小権限
gcloud iam service-accounts create api-sa
gcloud secrets add-iam-policy-binding db-url \
  --member=serviceAccount:api-sa@PROJ.iam.gserviceaccount.com \
  --role=roles/secretmanager.secretAccessor
gcloud run deploy api --service-account=api-sa@PROJ.iam.gserviceaccount.com \
  --ingress=internal-and-cloud-load-balancing --no-allow-unauthenticated \
  --set-secrets=DATABASE_URL=db-url:latest
```
```python
# 呼び出し側: 別Cloud Runサービスを呼ぶ(IDトークン)
import google.auth.transport.requests as r, google.oauth2.id_token as t
tok = t.fetch_id_token(r.Request(), "https://worker-xxxx.run.app")
requests.post(url, headers={"Authorization": f"Bearer {tok}"})
```

## トレードオフ
- **内部限定ingress**: 安全だが、LB追加でコスト・構成が増える。小規模なら invoker IAM だけでも実用的。
- **サービス別SA**: 管理数が増えるがTerraform等で自動化すれば安い。事故時の被害が大きく減る。
- **min-instances=0**: 低コストだがコールドスタートあり。認証初期化(JWKS取得)を遅延させない工夫が必要。
- **secretsを `latest` 参照**: 運用は楽だがローテーション時の再起動が読みにくい。重要なものはバージョン固定。

## チェックリスト
- [ ] サービスごとに専用SAがあり、Editor等の広い権限を持たない
- [ ] `allUsers` invoker は本当に公開すべきサービスのみ
- [ ] サービス間呼び出しはOIDCトークン+audience検証
- [ ] シークレットはSecret Manager経由、SAキーJSONは発行しない
- [ ] 非rootコンテナ・イメージ固定・脆弱性スキャンが有効
