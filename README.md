# AVL-tree-balancing-

"""
AVL tree: a binary search tree that rebalances itself after every insert.
balance factor = height(left) - height(right); it must stay -1, 0 or +1.
Fixes:  Left-Left   -> right rotation    Right-Right -> left rotation
        Left-Right  -> left, then right  Right-Left  -> right, then left
"""


class Node:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None
        self.height = 1               # a new node is a leaf


def height(node):
    return node.height if node else 0


def balance_factor(node):
    return height(node.left) - height(node.right) if node else 0


def update_height(node):
    node.height = 1 + max(height(node.left), height(node.right))


def rotate_right(y):
    # y is left-heavy: lift its left child x to the top.
    # x's old right subtree moves over to become y's left subtree.
    x = y.left
    y.left, x.right = x.right, y
    update_height(y)                  # y is lower now, so update it first
    update_height(x)
    return x                          # x is the new root of this subtree


def rotate_left(x):
    # x is right-heavy: lift its right child y to the top.
    # y's old left subtree moves over to become x's right subtree.
    y = x.right
    x.right, y.left = y.left, x
    update_height(x)
    update_height(y)
    return y


def insert(node, key):
    # 1. Normal BST insert
    if node is None:
        return Node(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    else:
        return node                   # duplicates are ignored

    # 2. Update height, then 3. check the balance factor
    update_height(node)
    balance = balance_factor(node)

    # 4. Imbalance (+2 or -2): fix it with one of four cases (prints show which)
    if balance > 1 and key < node.left.key:           # Left-Left
        print(f"  Imbalance at {node.key}: Left-Left -> right rotation")
        return rotate_right(node)
    if balance < -1 and key > node.right.key:         # Right-Right
        print(f"  Imbalance at {node.key}: Right-Right -> left rotation")
        return rotate_left(node)
    if balance > 1 and key > node.left.key:           # Left-Right
        print(f"  Imbalance at {node.key}: Left-Right -> left + right rotation")
        node.left = rotate_left(node.left)
        return rotate_right(node)
    if balance < -1 and key < node.right.key:         # Right-Left
        print(f"  Imbalance at {node.key}: Right-Left -> right + left rotation")
        node.right = rotate_right(node.right)
        return rotate_left(node)

    return node                       # already balanced


def inorder(node):
    return inorder(node.left) + [node.key] + inorder(node.right) if node else []


def preorder(node):
    return [node.key] + preorder(node.left) + preorder(node.right) if node else []


if __name__ == "__main__":
    for keys in ([10, 20, 30, 40, 50, 25],     # Right-Right (twice), Right-Left
                 [50, 40, 30, 10, 20]):        # Left-Left, Left-Right
        root = None
        for key in keys:
            print(f"Insert {key}")
            root = insert(root, key)
        print("Inorder :", inorder(root))
        print("Preorder:", preorder(root), end="\n\n")
        
