# B-Treeインデックスの仕組みと検索・挿入の計算量

## 概要
- B-Treeは、ディスク/ページ単位のアクセスに最適化された多分岐の平衡木。RDBのインデックスの標準実装（PostgreSQLのデフォルトはB+Tree系）。
- 「ディスクI/O回数を最小化する」ことが設計目的。ノード=1ページ（Postgresは8KB）で、1ノードに数百のキーを持てる。
- 実務では、WHERE/ORDER BY/JOINの速度、書き込み性能、複合インデックスの設計に直結する。

## 仕組みの要点
- 構造: ルート → 内部ノード → リーフノード。全リーフが同じ深さ（平衡）。
- 各ノードは「ソート済みキー + 子ポインタ」。キーの範囲で次に降りる子を決める。
- B+Tree: 実データ(TID)はリーフのみ、リーフ同士は双方向リンクで連結 → 範囲検索が高速。
- 検索: ルートから各ノードで二分探索しつつ降りる。深さは通常3〜4。
- 挿入: リーフに追加 → ページが満杯なら**分割(split)**し、中央キーを親へ昇格。親も満杯なら再帰的に分割、ルートが割れると高さ+1。
- 削除: 空きが閾値を下回ると隣接ノードと**マージ/再配分**（Postgresは遅延的で、VACUUMが回収）。
- 複合インデックス (a, b, c): aでソート→bでソート→c。**左端から順**にしか効かない（左端プレフィックス）。

## 計算量・パフォーマンス特性
- 検索/挿入/削除: O(log_m N)（mは分岐数、数百）。10億行でも高さ4前後。
- 範囲検索: O(log N + k)（kは取得件数）。リーフを辿るだけ。
- 書き込み増幅: INSERTごとにインデックス数分の更新 + 分割コスト。
- ランダムキー（UUIDv4）はページ分割・キャッシュ非効率、連番/UUIDv7は末尾追記で効率的。

## コード例（SQL）
```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at);

-- 効く: 左端 user_id を使う
EXPLAIN SELECT * FROM orders
WHERE user_id = 42 ORDER BY created_at DESC LIMIT 10;
-- → Index Scan using idx_orders_user_created

-- 効かない: 左端を飛ばす
EXPLAIN SELECT * FROM orders WHERE created_at > '2026-01-01';
-- → Seq Scan になりやすい

-- カバリング: テーブルアクセス不要(Index Only Scan)
CREATE INDEX idx_cov ON orders (user_id) INCLUDE (status);
```

## よくある誤解・落とし穴
- 「インデックスを貼れば常に速い」→ 選択性が低い列（boolean等）や小テーブルではSeq Scanの方が速く、プランナーも使わない。
- 「WHERE func(col)」「col LIKE '%abc'」「型不一致の暗黙キャスト」はインデックスが効かない（式インデックスや別手法を使う）。
- 複合インデックスの列順: 等価条件の列を先、範囲条件の列を後に。
- インデックスの増やしすぎは書き込み・ストレージ・VACUUM負荷を増やす。
- 更新の多い列へのインデックスはHOT更新を阻害する。

## 実務での使いどころ（FastAPI + Neon + Cloud Run）
- `EXPLAIN (ANALYZE, BUFFERS)` で実行計画を確認し、Seq Scanや大量のRows Removed by Filterを探す。
- 「ユーザー別の新着一覧」は `(user_id, created_at DESC)` の複合インデックス + LIMITでページング（OFFSETより keyset pagination が深いページでも高速）。
- 主キーはUUIDv7か連番を検討（挿入局所性）。
- Neonはストレージ課金・コールドスタートがあるため、不要インデックスの削除（`pg_stat_user_indexes` の idx_scan=0 を確認）で容量と書き込みを節約。
- 本番では `CREATE INDEX CONCURRENTLY` でロックを避ける。
