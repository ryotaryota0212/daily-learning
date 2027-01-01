# B-Treeインデックスの仕組みと計算量

## 概要
- B-Treeは、ディスク/ページ単位のI/Oを最小化するために設計された多分木。RDBのインデックスの事実上の標準。
- 「全件スキャン O(N)」を「O(log N)のページ読み込み」に変える。数億行でも木の高さは3〜4程度。
- 実務では、WHERE/JOIN/ORDER BYの高速化、インデックス設計、書き込み性能とのトレードオフ判断に直結する。

## 仕組みの要点
- ノード = 1ディスクページ（PostgreSQLは8KB）。1ノードに数百個のキーと子ポインタを持つ（高分岐）。
- 木は常に平衡：全リーフが同じ深さ。検索コストが安定する。
- 検索：ルート → 内部ノードでキー範囲を比較して子へ → リーフに到達。各ノード内は二分探索。
- PostgreSQLのB-Treeは実質B+Tree：
  - 実データ（TIDへのポインタ）はリーフのみ
  - リーフ同士は双方向リンクで連結 → 範囲検索・ORDER BYが高速
- 挿入：リーフに追加 → 満杯ならページ分割（split）→ 中央キーを親に昇格 → 親も満杯なら再帰的に分割。根が割れると高さ+1。
- 削除：キーを除去。ページがほぼ空なら併合。実際はVACUUMまで領域が残ることも多い。
- 複合インデックス (a, b)：aでソート後にbでソート。**左端から**のプレフィックスでのみ効く。

## 計算量・パフォーマンス特性
| 操作 | 計算量 |
|---|---|
| 検索（等価） | O(log_m N)（mは分岐数） |
| 範囲検索 | O(log N + k)（kは結果件数） |
| 挿入/削除 | O(log N)（分割・併合含む） |
| 空間 | O(N)（テーブルの10〜30%程度が目安） |

- 分岐数m≈300なら、3層で約2,700万、4層で約80億キーを格納可能。
- ルート付近はキャッシュに載るため、実際のディスクI/Oは1〜2回程度。
- 書き込みは「テーブル＋全インデックス」を更新 → インデックスが増えるほど書き込みが遅くなる。

## コード例（SQL）
```sql
CREATE INDEX idx_orders_user_created
  ON orders (user_id, created_at DESC);

-- 効く：左端 user_id を使う
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10;
-- → Index Scan using idx_orders_user_created

-- 効かない：左端 user_id がない
SELECT * FROM orders WHERE created_at > now() - interval '1 day';
-- → Seq Scan になりうる（別インデックスが必要）
```

## よくある誤解・落とし穴
- 「インデックスを貼れば必ず速い」→ 選択性が低い列（boolean等）や小さいテーブルではSeq Scanの方が速く、プランナーも使わない。
- 関数適用（`WHERE lower(email)=...`）やカラムの型変換でインデックスが無効化される。式インデックスで対応。
- `LIKE '%foo'`（前方不定）はB-Treeで使えない。前方一致 `'foo%'` のみ可（ロケール/opclassに注意）。
- 複合インデックスの列順序が重要。等価条件の列を先、範囲条件の列を後に。
- UUIDv4等のランダムキーは挿入位置が散らばり、ページ分割とキャッシュ効率悪化を招く。UUIDv7や連番は追記中心で有利。
- 未使用インデックスは書き込みコストとストレージを浪費するだけ。

## 実務での使いどころ（FastAPI + Neon + Cloud Run）
- まず `EXPLAIN (ANALYZE, BUFFERS)` で実行計画を確認してからインデックスを追加する。
- APIの典型クエリ（`WHERE user_id=? ORDER BY created_at DESC LIMIT n`）は複合インデックスでソートまで吸収できる。
- Neonはストレージ課金・書き込みI/Oの観点から、不要インデックスを `pg_stat_user_indexes`（idx_scan=0）で定期棚卸しする。
- 本番テーブルへの追加は `CREATE INDEX CONCURRENTLY` でロックを避ける。
- 主キーにUUIDを使うならv7を検討し、挿入の局所性を確保する。
