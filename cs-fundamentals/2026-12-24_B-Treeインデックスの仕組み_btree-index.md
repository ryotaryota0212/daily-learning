# B-Treeインデックスの仕組みと計算量

## 概要
- B-Treeは、ディスク/ページ単位のI/Oを最小化するために設計された多分岐の平衡木。RDBのインデックスの標準実装（PostgreSQLのデフォルトはB+Tree系）。
- 「なぜ遅いか」の本質は比較回数ではなくディスクI/O回数。分岐数を数百にして木の高さを3〜4に抑える。
- 実務では、インデックス設計・EXPLAINの読み方・書き込み性能の劣化原因の理解に直結する。

## 仕組みの要点
- 1ノード = 1ページ（PostgreSQLは8KB）。1ノードに数百個のキーと子ポインタを格納。
- 全リーフが同じ深さ（平衡）。ノードは半分以上埋まるよう保たれる。
- B+Tree: 内部ノードはキーのみ、実データ(TID)はリーフのみ。リーフ同士は双方向リンクで繋がる → 範囲検索が高速。
- 検索: ルートから各ノード内で二分探索 → 子へ降りる → リーフに到達。
- 挿入: リーフに追加。満杯ならページ分割(split)し、中央キーを親へ昇格。親も満杯なら再帰的に分割、ルートが割れると高さ+1。
- 削除: キー除去。極端に空になればマージ/再配分（PostgreSQLは遅延的で、VACUUMで回収）。
- 複合インデックス (a, b, c) は a → b → c の辞書順でソートされる。

## 計算量・パフォーマンス特性
- 検索・挿入・削除: O(log_m N)（mは分岐数）。ディスクI/O回数 ≈ 木の高さ。
- 例: 分岐数300なら 3層で約2700万件、4層で約81億件。つまり実質3〜4回のページ読み込み。
- 範囲検索: O(log N + k)（kは結果件数）。リーフを順に辿るだけ。
- 書き込み増幅: インデックスが増えるほどINSERT/UPDATEのコストが増加（各インデックスも更新）。
- ランダムキー（UUIDv4）はページ分割・キャッシュミスが多発。連番/UUIDv7は末尾追記で効率的。

## コード例（SQL）
```sql
CREATE INDEX idx_orders_user_created
  ON orders (user_id, created_at DESC);

-- 効く: 先頭列を使う
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10;
-- → Index Scan using idx_orders_user_created

-- 効かない: 先頭列(user_id)なし
SELECT * FROM orders WHERE created_at > now() - interval '1 day';
-- → Seq Scan になりやすい
```

## よくある誤解・落とし穴
- 「インデックスを貼れば必ず速い」→ 選択率が低い（結果が全体の数十%）ならSeq Scanの方が速く、オプティマイザもそう選ぶ。
- 複合インデックスの列順が重要（最左一致）。等価条件の列を先、範囲条件の列を後に。
- `WHERE lower(email) = ...` や `col::text` など列への関数適用はインデックスが効かない（式インデックスが必要）。
- `LIKE '%abc'`（前方不定）はB-Treeでは使えない。前方一致 `LIKE 'abc%'` は可（照合順序に注意）。
- インデックス過多は書き込み遅延とストレージ肥大を招く。未使用インデックスは `pg_stat_user_indexes` で確認して削除。
- UPDATE/DELETE後の肥大（bloat）はVACUUM/REINDEXで対処。

## 実務での使いどころ（FastAPI + Neon + Cloud Run）
- Neon(PostgreSQL)ではI/OとコンピュートのコストがCold start・課金に響くため、必要最小限のインデックスで読み込みページ数を減らす。
- 一覧APIは「WHERE user_id = ? ORDER BY created_at DESC LIMIT n」の形に合わせた複合インデックスを作成し、ページネーションはOFFSETよりキーセット方式（`created_at < :cursor`）を採用。
- 主キーはUUIDv7か連番にして挿入局所性を確保。
- 遅いエンドポイントは `EXPLAIN (ANALYZE, BUFFERS)` で Seq Scan / 読み込みバッファ数を確認する習慣をつける。
- マイグレーション時の本番インデックス作成は `CREATE INDEX CONCURRENTLY` でロックを避ける。
