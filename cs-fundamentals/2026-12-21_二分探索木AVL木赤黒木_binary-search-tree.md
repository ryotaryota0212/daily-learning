# 二分探索木・AVL木・赤黒木の基本と計算量

## 概要
- 二分探索木(BST)は「左 < 親 < 右」の順序を保つ木で、探索・挿入・削除を木の高さ h に比例する時間で行う。
- 偏ったデータを入れると高さが n になり O(n) に劣化する。これを防ぐのが自己平衡木(AVL木・赤黒木)。
- 実務ではDBインデックス(B木系)、`std::map`、Javaの`TreeMap`などの土台になる考え方。

## 仕組みの要点
- **BST**: 探索は根から「小さければ左、大きければ右」と1段ずつ降りる。毎回候補が絞られる。
- **偏り問題**: 1,2,3,4… と昇順で挿入すると右にだけ伸び、連結リストと同じ形になる。
- **AVL木**: 全ノードで左右の部分木の高さの差が1以下。違反したら回転で修復。
  - 回転の種類: LL(右回転)、RR(左回転)、LR・RL(二重回転)。
  - 厳密に平衡 → 探索が速い。ただし挿入・削除の回転が多め。
- **赤黒木**: ノードに赤/黒の色を持たせ、以下のルールで平衡を緩く保つ。
  - 根は黒、赤の子は黒(赤が連続しない)、根から葉までの黒ノード数は一定。
  - 最長経路は最短経路の高々2倍 → 高さは O(log n)。
  - 回転と色の塗り替えで修復。回転回数はAVLより少ない。
- **中順走査(in-order)**: 左→親→右の順で巡回すると昇順に取り出せる。範囲検索に強い。

## 計算量・パフォーマンス特性
| 構造 | 探索 | 挿入 | 削除 | 備考 |
|---|---|---|---|---|
| BST(平均) | O(log n) | O(log n) | O(log n) | ランダム挿入時 |
| BST(最悪) | O(n) | O(n) | O(n) | ソート済み入力 |
| AVL | O(log n) | O(log n) | O(log n) | 高さ ≤ 約1.44 log n |
| 赤黒木 | O(log n) | O(log n) | O(log n) | 高さ ≤ 2 log n、更新が軽い |
- 空間計算量は全て O(n)。
- 読み取り中心ならAVL、更新が多いなら赤黒木が有利。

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

def inorder(node):  # 昇順で取り出せる
    if node:
        yield from inorder(node.left)
        yield node.key
        yield from inorder(node.right)
```

## よくある誤解・落とし穴
- 「BSTなら常にO(log n)」は誤り。平衡化しないと最悪O(n)。
- ハッシュテーブルの方が速いとは限らない。順序付き走査・範囲検索・最小/最大取得はBST系が得意。
- Pythonの標準には平衡木が無い。`dict`はハッシュ、ソート済みが必要なら`bisect`や`sortedcontainers`を使う。
- 再帰実装は偏った木でスタックオーバーフローの恐れがある。
- DBは二分木ではなく、ディスクI/O削減のためB木(多分木)を使う。「高さを低く」という目的は同じ。

## 実務での使いどころ(FastAPI + Neon + Cloud Run)
- Neon(PostgreSQL)のインデックスはB-Tree。`created_at`の範囲検索や`ORDER BY`が速いのは、木が順序を保つため。
- 偏りの考え方は「自動採番IDの連番挿入」や「ランダムUUIDによるインデックス断片化」の理解に役立つ。
- アプリ内で順序付きデータが必要なら、毎回`sorted()`(O(n log n))するより、`bisect.insort`やソート済みコンテナを検討する。
- Cloud Runはインスタンスが入れ替わるため、メモリ上の木は永続化されない。永続・共有が必要なものはDBに任せる。
