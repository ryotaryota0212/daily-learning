# B-Treeインデックスの仕組みと計算量

## 概要
- B-TreeはRDBのインデックスの標準構造。ディスク（ページ単位I/O）に最適化された多分木。
- 「全件スキャン O(N)」を「数回のページ読み込み O(log N)」に変える。
- 実務では WHERE / JOIN / ORDER BY の速度、書き込み性能、ストレージ容量に直結する。

## 仕組みの要点
- 1ノード = 1ページ（PostgreSQLは8KB）。1ノードに数百のキーと子ポインタを持つ（高ファンアウト）。
- 木の高さは極めて低い：ファンアウト500なら 3層で約1.25億件、4層で約600億件。
- 全リーフは同じ深さ（平衡）。挿入・削除で常に平衡を維持する。
- 実際のRDBは B+Tree：
  - 内部ノードはキーと子への道しるべのみ、実データ(TIDなど)はリーフのみ。
  - リーフ同士が双方向リンクで連結 → 範囲検索・ORDER BYが高速。
- 検索：ルートから各ノード内で二分探索し、子へ降りる → リーフに到達。
- 挿入：リーフに追加。満杯なら分割(split)し、中央キーを親へ昇格。親も満杯なら再帰的に分割。根が割れると高さ+1。
- 削除：キー削除後に空きが多ければ兄弟と併合/再分配。（PostgreSQLはVACUUMで回収）
- なぜ二分木ではなく多分木か：ディスク/ページ読み込み回数（I/O）が支配的。高さを減らす＝I/Oを減らす。

## 計算量・パフォーマンス特性
- 検索・挿入・削除：O(log_B N)（Bはファンアウト）。I/O回数は高さ程度（3〜4回）。
- 範囲検索：O(log_B N + k)（kは結果件数、リーフを順に辿る）。
- 空間：O(N)。インデックスは追加のディスク/メモリを消費。
- 書き込み増幅：INSERT/UPDATEのたびに全インデックスを更新する必要がある。
- 複合インデックス (a, b)：最左プレフィックス則。`a` のみ・`a AND b` には効くが、`b` のみには効かない。
- ランダムUUID(v4)主キーはページ分割とキャッシュ効率悪化を招く。順序性のあるID(UUIDv7等)が有利。

## コード例（SQL）
```sql
CREATE TABLE users (id bigserial PRIMARY KEY, email text, created_at timestamptz);
CREATE INDEX idx_users_email ON users (email);
-- 複合インデックス：等価条件の列を先、範囲条件の列を後に
CREATE INDEX idx_users_created ON users (email, created_at);

EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'a@example.com';
-- Index Scan using idx_users_email ... が出れば利用されている
```

## よくある誤解・落とし穴
- 「インデックスを貼れば必ず速い」→ 選択性が低い列（性別など）や小さいテーブルでは Seq Scan の方が速くPlannerも選ばない。
- 関数適用 `WHERE lower(email) = ...` や `LIKE '%abc'`（前方不定）はインデックスが効かない（式インデックス/pg_trgmで対応）。
- 型不一致の暗黙キャストでインデックスが使われないことがある。
- インデックスの貼りすぎは書き込み遅延・容量増の原因。未使用インデックスは `pg_stat_user_indexes` で確認して削除。
- B-Treeは等価・範囲・ソートに強いが、全文検索やJSONB内部検索にはGIN等が適する。

## 実務での使いどころ（FastAPI + Neon + Cloud Run）
- 外部キー列（user_id等）にはインデックスを明示的に作る（PostgreSQLは自動作成しない）。
- 一覧APIの `WHERE user_id=? ORDER BY created_at DESC LIMIT 20` は `(user_id, created_at DESC)` の複合インデックスで高速化。
- ページネーションは OFFSET ではなくキーセット方式（`WHERE created_at < :last`）にするとB-Treeの恩恵が最大化。
- Neonはストレージ課金・コールドスタートの影響があるため、不要インデックスを減らし、`EXPLAIN (ANALYZE, BUFFERS)` でI/Oを確認する習慣をつける。
