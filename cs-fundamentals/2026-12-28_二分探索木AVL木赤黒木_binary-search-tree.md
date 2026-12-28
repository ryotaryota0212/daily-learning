# 二分探索木・AVL木・赤黒木の基本と計算量

## 概要
- 二分探索木(BST)は「順序付きデータの探索・挿入・削除」を平均 O(log n) で行う基本構造。
- 偏ると O(n) に劣化するため、自己平衡木(AVL・赤黒木)が使われる。
- 実務: DBのインデックス(B木系の親戚)、C++ `std::map`、Java `TreeMap` の内部、範囲検索・ソート済み走査の理解に効く。

## 仕組みの要点
### 二分探索木(BST)
- 不変条件: 左の子孫 < ノード < 右の子孫
- 探索: 比較して左右どちらかへ降りるだけ(毎回半分を捨てる)
- 挿入: 探索して空いた位置に葉として追加
- 削除: 子0個→除去 / 子1個→子で置換 / 子2個→右部分木の最小値(後継者)で置換
- 中順走査(左→根→右)で昇順に取り出せる
- 弱点: ソート済みデータを順に挿入すると一本鎖(連結リスト状)になる

### AVL木
- 全ノードで「左右の高さの差 ≤ 1」を厳密に維持
- 崩れたら回転(単回転 LL/RR、二重回転 LR/RL)で修復
- 高さ ≈ 1.44 log n。探索が速い(読み取り中心向き)

### 赤黒木
- 各ノードに赤/黒の色。ルートは黒、赤の子は黒、どの経路も黒ノード数が同じ
- 最長経路 ≤ 最短経路の2倍 に収まる(緩い平衡)
- 回転と色替えの回数が少なく、挿入・削除が安い(書き込み多めに向く)

## 計算量・パフォーマンス特性
| 構造 | 探索 | 挿入 | 削除 | 最悪の高さ |
|---|---|---|---|---|
| BST(平均) | O(log n) | O(log n) | O(log n) | - |
| BST(最悪) | O(n) | O(n) | O(n) | n |
| AVL | O(log n) | O(log n) | O(log n) | ~1.44 log n |
| 赤黒木 | O(log n) | O(log n) | O(log n) | ~2 log n |
- 空間: O(n)。ポインタ分のメモリ・キャッシュ局所性の悪さが実測では効く

## コード例(Python)
```python
class Node:
    def __init__(self, k): self.k, self.l, self.r = k, None, None

def insert(n, k):
    if n is None: return Node(k)
    if k < n.k: n.l = insert(n.l, k)
    elif k > n.k: n.r = insert(n.r, k)
    return n

def inorder(n):
    if n:
        yield from inorder(n.l); yield n.k; yield from inorder(n.r)

root = None
for x in [5, 2, 8, 1, 3]: root = insert(root, x)
print(list(inorder(root)))  # [1, 2, 3, 5, 8]
```

## よくある誤解・落とし穴
- 「BSTは常に O(log n)」→ 平衡しなければ最悪 O(n)
- 「赤黒木はAVLより常に速い」→ 挿入削除は有利だが、探索はAVLが浅い分わずかに有利
- ハッシュテーブルとの違い: 木は順序・範囲検索・最小最大が得意、単純な一致検索はハッシュが O(1)
- 再帰が深くなるとスタックオーバーフロー(Pythonの再帰上限 約1000)に注意
- ディスク上ではノードが2分岐だと深すぎるため、多分岐のB木が使われる

## 実務での使いどころ(FastAPI + Neon + Cloud Run)
- Neon(PostgreSQL)のインデックスはB木。`WHERE created_at BETWEEN ...` や `ORDER BY` が速いのは順序構造のおかげ
- 範囲検索・ソート済み取得が必要ならPythonでは `bisect` や `sortedcontainers.SortedList` を使う(標準にTreeMapは無い)
- 一致検索のみなら `dict`、順序が要るなら木系、と要件で選ぶ
- Cloud Runのインスタンス内キャッシュで順序付き構造が必要な場面(直近N件、期間検索)の設計判断に使える
