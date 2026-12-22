# 二分探索木・AVL木・赤黒木の基本と計算量

## 概要
- 二分探索木(BST)は「順序付きデータ」を O(log n) で検索・挿入・削除するための基本構造。
- 偏ると連結リスト並みの O(n) に劣化するため、自己平衡木(AVL・赤黒木)が生まれた。
- 実務では DB のインデックス(B-Tree の親戚)、C++ `std::map`、Java `TreeMap`、Linux CFS スケジューラ等で使われる。

## 仕組みの要点
- **BST の不変条件**: 任意のノードで 左部分木 < 自身 < 右部分木
- **検索**: 根から比較して左右に降りる。1回ごとに探索範囲が(平衡なら)半分になる
- **挿入**: 検索と同じ経路で葉まで降り、空いた位置に追加
- **削除**: 子0個→除去 / 子1個→子で置換 / 子2個→右部分木の最小値で置換
- **退化**: 昇順データを順に挿入すると右一直線の木になり高さ n
- **AVL木**: 各ノードで左右の高さ差 ≤ 1 を維持。違反したら回転(LL/RR/LR/RL)で修復。検索が速い(厳密な平衡)
- **赤黒木**: 色(赤/黒)の規則で「最長経路 ≤ 最短経路の2倍」を保証。回転と色替えで修復。挿入・削除の回転回数が少ない
- **回転**: 順序の不変条件を保ったまま親子関係を入れ替える O(1) 操作

## 計算量・パフォーマンス特性
| 構造 | 検索 | 挿入/削除 | 高さ |
|---|---|---|---|
| BST(平均) | O(log n) | O(log n) | ≈ log n |
| BST(最悪) | O(n) | O(n) | n |
| AVL | O(log n) | O(log n) | ≤ 1.44 log n |
| 赤黒木 | O(log n) | O(log n) | ≤ 2 log n |

- 読み取り中心 → AVL、更新が多い → 赤黒木が有利
- 順序走査(in-order)は O(n) でソート済み出力になる
- ハッシュテーブルと違い「範囲検索」「最小/最大」「前後の要素」が得意

## コード例(Python)
```python
class Node:
    def __init__(self, key):
        self.key, self.left, self.right = key, None, None

def insert(node, key):
    if node is None:
        return Node(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    return node

def inorder(node):  # ソート済みで列挙
    if node:
        yield from inorder(node.left)
        yield node.key
        yield from inorder(node.right)
```

## よくある誤解・落とし穴
- 「BST なら常に O(log n)」→ 挿入順次第で O(n)。平衡化が必須
- 「AVL の方が常に優秀」→ 回転が多く更新コストが高い。用途で選ぶ
- 「赤黒木は完全に平衡」→ 緩い平衡。高さは最大 2 log n
- ディスク/DBでは木が深いと I/O が増えるため、二分木ではなく多分木の B-Tree を使う
- 再帰実装は退化した木でスタックオーバーフローの恐れ

## 実務での使いどころ(FastAPI + Neon + Cloud Run)
- Neon(PostgreSQL)のインデックスは B-Tree。「平衡木で範囲検索が速い」原理は同じ
- `ORDER BY` / `BETWEEN` / `LIKE 'abc%'` がインデックスで効くのは順序構造だから
- Python 標準に平衡木はない。順序付き集合が要るなら `bisect` + list か `sortedcontainers` を使う
- 完全一致だけなら dict(ハッシュ)、範囲・順序が必要なら木構造、と使い分ける
