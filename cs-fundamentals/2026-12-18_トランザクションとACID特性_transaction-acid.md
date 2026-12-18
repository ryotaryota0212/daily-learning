# トランザクションとACID特性

## 概要
- トランザクションは「複数の操作を1つの不可分な単位として扱う」仕組み。
- 送金のように「引き落とし成功・入金失敗」といった中途半端な状態を防ぐ。
- ACIDはその品質を表す4特性。DB選定・バグ調査・同時実行制御の土台になる。
- 実務では二重課金、在庫の食い違い、race conditionの原因切り分けに直結する。

## 仕組みの要点
- **A (Atomicity 原子性)**: 全部成功か全部なし。失敗時はROLLBACKで元に戻す。
  - 実装: UNDOログ / MVCCで旧バージョンを保持し、COMMITされるまで他者に見せない。
- **C (Consistency 一貫性)**: COMMIT前後で制約(PK、FK、CHECK、UNIQUE)が守られる。
  - DBが保証するのは制約まで。業務ルールはアプリ側の責任。
- **I (Isolation 分離性)**: 並行トランザクションが互いに干渉しない(ように見える)。
  - 実装: ロック or MVCC。強さは分離レベルで調整する。
- **D (Durability 永続性)**: COMMIT後はクラッシュしてもデータが残る。
  - 実装: WAL。COMMIT時にログをディスクへfsyncしてから応答する。

### 分離レベルと起きうる異常
| レベル | Dirty Read | Non-repeatable Read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | あり | あり | あり |
| READ COMMITTED (PostgreSQL既定) | なし | あり | あり |
| REPEATABLE READ | なし | なし | PGではなし |
| SERIALIZABLE | なし | なし | なし |

- 強いほど安全だが、待ち・リトライ(serialization failure)が増えスループットは下がる。
- Lost Update(読んで→計算して→書く)はREAD COMMITTEDで起きうる。

## 計算量・パフォーマンス特性
- トランザクションが長いほどロック保持・旧バージョン滞留(bloat)が増える。
- COMMITごとのfsyncが主要コスト。小さな更新を1件ずつCOMMITすると遅い → バッチ化。
- SERIALIZABLEは衝突時にabortされるため、アプリ側のリトライが必須。

## コード例
```sql
-- 送金: 原子性 + 行ロックでLost Updateを防ぐ
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;  -- 行ロック
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- 途中で失敗したら ROLLBACK で全て取消

-- アトミックな更新式なら読み出し不要
UPDATE stock SET qty = qty - 1 WHERE id = 10 AND qty > 0;
```

## よくある誤解・落とし穴
- 「トランザクションを張れば並行でも安全」→ READ COMMITTEDではLost Update/Write Skewが起きる。
- 「ACIDのC = 業務的に正しい」→ 制約の範囲のみ。
- 外部API呼び出し(メール、決済)はROLLBACKできない。トランザクション内で呼ばない。
- トランザクション内でユーザー入力待ち・長い処理 → ロック長期保持、接続枯渇。
- デッドロック: ロック順序を揃える。検出時はリトライ。
- 例外でROLLBACK漏れ → コネクションが「idle in transaction」で残る。

## 実務での使いどころ (FastAPI + Neon + Cloud Run)
- FastAPIではリクエスト単位でセッション/トランザクションを張り、`with session.begin():` 等で成功時COMMIT・例外時ROLLBACKを保証する。
- Neon(PostgreSQL)は既定READ COMMITTED。残高・在庫は `FOR UPDATE` かアトミックUPDATE、または楽観ロック(versionカラム)で守る。
- Cloud Runはスケールアウトで接続が増える。トランザクションは短く保ち、Neonのpooler(PgBouncer)利用時はtransactionモードの制約(セッション状態に依存しない)に注意。
- 冪等性キーとUNIQUE制約を組み合わせ、リトライによる二重処理を防ぐ。
- 決済など外部副作用は、COMMIT後に実行 or アウトボックステーブルで非同期化。
