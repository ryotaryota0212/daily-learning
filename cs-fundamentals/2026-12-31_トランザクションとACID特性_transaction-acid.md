# トランザクションとACID特性

## 概要
- トランザクションは「複数の操作を1つの不可分な作業単位として扱う」仕組み。
- 送金・在庫引当・注文確定など、途中失敗で中途半端な状態が残ると致命的な処理で必須。
- ACIDは「何を保証するか」の4性質。分離レベルの選択は性能と正しさのトレードオフ。
- 実務では二重課金、在庫のマイナス、競合による更新消失の防止に直結する。

## 仕組みの要点
- **Atomicity（原子性）**: 全部成功か全部なし。失敗時は ROLLBACK で undo ログ等を使い元に戻す。
- **Consistency（一貫性）**: 制約（PK、FK、CHECK、UNIQUE）を満たした状態から満たした状態へ遷移。アプリ側の不変条件も含む。
- **Isolation（分離性）**: 同時実行しても、直列実行したのと同じ結果に見えるようにする。
- **Durability（永続性）**: COMMIT 後はクラッシュしても消えない。WAL を fsync してから COMMIT 応答する。
- 分離レベルと起きうる異常:
  - READ COMMITTED: ダーティリード防止。ノンリピータブルリードは起きる（PostgreSQLの既定）
  - REPEATABLE READ: スナップショット固定。PostgreSQLではファントムも防ぐが、write skew は起きうる
  - SERIALIZABLE: 完全な直列化可能性。競合時は失敗するのでリトライ前提
- 実装方式: ロック（2PL）か MVCC。PostgreSQLは MVCC で「読みは書きをブロックしない」。

## 計算量・パフォーマンス特性
- トランザクションが長いほどロック保持・古い行版の保持（bloat）が増える。
- 分離レベルが高いほど競合・リトライが増え、スループットは下がる。
- COMMIT 時の fsync がレイテンシの下限。まとめてコミットすればスループットは上がる。
- デッドロックは検出され、片方が強制 ABORT される。

## コード例
```python
# 送金: 行ロックで更新消失を防ぐ（psycopg）
with conn.transaction():              # 例外でROLLBACK、正常終了でCOMMIT
    cur.execute("SELECT balance FROM accounts WHERE id=%s FOR UPDATE", (src,))
    (bal,) = cur.fetchone()
    if bal < amount:
        raise ValueError("insufficient")
    cur.execute("UPDATE accounts SET balance=balance-%s WHERE id=%s", (amount, src))
    cur.execute("UPDATE accounts SET balance=balance+%s WHERE id=%s", (amount, dst))
```

## よくある誤解・落とし穴
- 「トランザクションを張れば競合しない」→ READ COMMITTED では read-modify-write が競合する。`FOR UPDATE` か原子的な `UPDATE ... SET x = x - 1` を使う。
- ACIDのC はDBが全て保証するわけではない。業務ルールは制約化するか自分で守る。
- SERIALIZABLE / REPEATABLE READ のシリアライズ失敗（SQLSTATE 40001）はリトライが必須。
- トランザクション内で外部API呼び出しをしない。長時間保持と、ロールバックできない副作用が問題になる。
- ORMの自動コミット設定を把握していないと、意図せず部分コミットになる。

## 実務での使いどころ（FastAPI + Neon + Cloud Run）
- FastAPIでは1リクエスト=1トランザクションを依存関係（Depends）で管理し、例外時はロールバックする。
- Neon（PostgreSQL）の既定は READ COMMITTED。在庫・残高は `FOR UPDATE` か原子的UPDATEで守る。
- Cloud Run はインスタンスが並列にスケールするため、アプリ内ロックは無効。排他はDB側で行う。
- 冪等性キー（UNIQUE制約）と組み合わせれば、リトライやリクエスト重複でも二重処理を防げる。
- アイドルのままのトランザクションはコネクションを占有する。タイムアウトを設定する。
