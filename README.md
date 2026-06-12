#  Struktur Data "Tree" (Pohon)

Dalam dunia pemrograman dan komputer, **Tree (Pohon)** adalah cara menyimpan data yang bentuknya **bertingkat (hierarkis)**. 

Berbeda dengan antrean di kasir yang sifatnya lurus memanjang dari depan ke belakang (seperti *Array* atau *Linked List*), struktur *Tree* menyebar dari atas ke bawah. 

### 🌳 Analogi di Dunia Nyata
Cara termudah memahami *Tree* adalah dengan membayangkan **Bagan Struktur Organisasi Perusahaan** atau **Silsilah Keluarga**:
* Di posisi paling puncak ada seorang Direktur Utama.
* Di bawah Direktur Utama, ada Manajer.
* Di bawah Manajer, ada Staf atau Karyawan.

Data di dalam komputer sering kali memiliki bentuk bertingkat seperti ini (misalnya struktur folder/direktori di laptop Anda, di mana folder utama memiliki sub-folder, dan sub-folder memiliki file).

### 📖 Istilah-Istilah Penting
Dalam *Tree*, ada beberapa istilah standar yang sering digunakan:
1. **Node (Simpul):** Setiap titik yang berisi data. (Misal: Kotak berisi nama 'A', 'B', 'C').
2. **Root (Akar):** Titik paling atas atau awal dari pohon. (Misal: Direktur Utama).
3. **Edge (Garis):** Garis penghubung yang menunjukkan hubungan atasan-bawahan antar *Node*.
4. **Leaf (Daun):** Titik paling ujung atau bawah yang sudah tidak punya bawahan lagi. (Misal: Staf biasa).

---

## 📊 Visualisasi Kode Program Anda

Pada kode C++ yang Anda berikan, program membuat sebuah pohon biner (*Binary Tree*, di mana maksimal setiap titik hanya punya 2 cabang: kiri dan kanan). Bentuk visual dari kode Anda adalah seperti ini:

```text
        [ A ]           <-- ROOT (Akar)
       /     \
    [ B ]   [ C ]       <-- Cabang level 1
   /     \       \
 [ D ]  [ E ]   [ F ]   <-- LEAF (Daun / Titik paling ujung)
```

## 🚶‍♂️ Cara Menelusuri Pohon (Traversal)
Karena bentuknya bercabang, komputer butuh aturan khusus untuk "membaca" atau mengunjungi setiap titik. Kode Anda mendemonstrasikan 4 cara berbeda:

1. **Preorder (Akar -> Kiri -> Kanan):**
   *Cetak dari atas, lalu susuri semua bagian kiri sampai habis, baru ke kanan.*
   Hasil: `A B D E C F`
2. **Inorder (Kiri -> Akar -> Kanan):**
   *Cetak dari paling kiri, lalu ke atasnya, lalu ke kanannya.*
   Hasil: `D B E A C F`
3. **Postorder (Kiri -> Kanan -> Akar):**
   *Cetak dari anak-anaknya dulu (kiri lalu kanan), baru terakhir ke induk/akarnya.*
   Hasil: `D E B F C A`
4. **Level Order (Per Tingkat):**
   *Cetak mendatar lapis demi lapis dari atas ke bawah.*
   Hasil: `A B C D E F`

---

## 💻 Kode Program C++ (Original)


```cpp
#include <iostream>
#include <queue>
using namespace std;

struct Node {
  char data;
  Node *left;
  Node *right;

  Node(char val) {
    data = val;
    left = right = NULL;
  }
};

void preorder(Node *root) {
  if (root == NULL) return;
  cout << root->data << " ";
  preorder(root->left);
  preorder(root->right);
}

void inorder(Node *root) {
  if (root == NULL) return;
  inorder(root->left);
  cout << root->data << " ";
  inorder(root->right);
}

void postorder(Node *root) {
  if (root == NULL) return;
  postorder(root->left);
  postorder(root->right);
  cout << root->data << " ";
}

void levelOrder(Node *root) {
  if (root == NULL) return;
  queue<Node *> q;
  q.push(root);
  while (!q.empty()) {
    Node *current = q.front();
    q.pop();
    cout << current->data << " ";
    if (current->left != NULL) q.push(current->left);
    if (current->right != NULL) q.push(current->right);
  }
}

int main() {
  Node *root = new Node('A');
  root->left = new Node('B');
  root->right = new Node('C');
  root->left->left = new Node('D');
  root->left->right = new Node('E');
  root->right->right = new Node('F');

  cout << "Preorder : "; preorder(root);
  cout << "\nInorder : "; inorder(root);
  cout << "\nPostorder : "; postorder(root);
  cout << "\nLevelOrder: "; levelOrder(root);

  return 0;
}
```
Output:
```
Preorder : A B D E C F 
Inorder : D B E A C F 
Postorder : D E B F C A 
LevelOrder: A B
```
