# CORS・CSP・セキュリティヘッダーの正しい設定

## 概要
- ブラウザは「同一オリジンポリシー」を前提に動く。CORS・CSPなどのヘッダーはその例外/制限を**サーバー側が宣言**する仕組み。
- 設定ミス（`*` の乱用、CSP無し）はXSSやデータ漏洩に直結する。コードを直さなくてもヘッダーで被害を大きく減らせる。
- 「動かないから全許可」は最悪の意思決定。最小権限で許可リストを設計する力が問われる。

## 仕組みの要点
- **CORS**: 別オリジンからのJS通信をブラウザが許可するか判定。サーバーが `Access-Control-Allow-Origin` で宣言。
  - 単純リクエスト以外は preflight（OPTIONS）が先行。`Access-Control-Max-Age` でキャッシュ可。
  - Cookie/認証情報付きは `Allow-Credentials: true` が必要で、この場合 `Allow-Origin: *` は禁止。
  - CORSは**ブラウザの保護**であり、curlや他サーバーからのアクセスは防げない（認証の代替ではない）。
- **CSP**: 読み込み可能なスクリプト/画像/接続先を制限。XSSの被害軽減（多層防御）。
  - `default-src 'self'` を基本に、必要なものだけ追加。`'unsafe-inline'` は避け nonce/hash を使う。
  - 導入は `Content-Security-Policy-Report-Only` で違反を観測してから強制へ。
- **その他ヘッダー**
  - `Strict-Transport-Security`: HTTPS強制（HSTS）
  - `X-Content-Type-Options: nosniff`: MIMスニッフィング防止
  - `X-Frame-Options: DENY` / CSP `frame-ancestors`: クリックジャッキング対策
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy`: カメラ等のブラウザ機能を無効化

## アンチパターン vs 正しい設計
| アンチパターン | 正しい設計 |
|---|---|
| `allow_origins=["*"]` + credentials | 本番ドメインの明示リスト（環境変数管理） |
| リクエストの `Origin` をそのまま反射 | 許可リストと完全一致比較 |
| 正規表現で `endswith("example.com")` | `evil-example.com` を通す。完全一致かスキーム込みで検証 |
| CSPに `unsafe-inline` `unsafe-eval` | nonce/hash、外部JSは許可ドメイン限定 |
| CORSで「認証した気」になる | 認可はサーバー側でFirebase IDトークン検証 |
| 開発用設定が本番に残る | 環境別設定＋デプロイ前チェック |

## 設計例（FastAPI）
```python
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
import os

app = FastAPI()
ORIGINS = os.environ["ALLOWED_ORIGINS"].split(",")  # https://app.example.com

app.add_middleware(CORSMiddleware, allow_origins=ORIGINS,
    allow_credentials=True, allow_methods=["GET","POST","PUT","DELETE"],
    allow_headers=["Authorization","Content-Type"], max_age=600)

@app.middleware("http")
async def security_headers(req: Request, call_next):
    res = await call_next(req)
    res.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    res.headers["X-Content-Type-Options"] = "nosniff"
    res.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    res.headers["Content-Security-Policy"] = "default-src 'none'; frame-ancestors 'none'"  # APIは厳格に
    return res
```
- API（JSON返却）のCSPは `default-src 'none'` で十分。フロント配信側（Firebase Hosting等）で `script-src 'self'` などを設定。
- Cloud Run前段のロードバランサ/Cloudflareでヘッダーを一括付与する選択肢もある（アプリ修正不要）。

## トレードオフ
- **厳格CSP vs 開発速度**: サードパーティ（解析・広告）が増えるほど維持コスト増。Report-Onlyで段階導入。
- **HSTS preload**: 効果大だが取り消しが困難。サブドメイン全てHTTPS確認後に。
- **アプリ側 vs エッジ側設定**: エッジは一元管理で楽、アプリ側はテスト容易・環境差異が少ない。
- **preflightのMax-Age**: 長いと遅延削減、短いと設定変更が早く反映。

## チェックリスト
- [ ] `allow_origins` は明示リストで、本番に `*` が残っていない
- [ ] credentials利用時にOriginを反射していない
- [ ] CORSに頼らず、全APIでIDトークン検証・認可をしている
- [ ] CSPをReport-Onlyで試験後に強制し、`unsafe-inline` を排除した
- [ ] HSTS / nosniff / frame-ancestors / Referrer-Policy を付与し、securityheaders.com等で確認した
