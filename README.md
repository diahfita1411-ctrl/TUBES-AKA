# Pencarian Produk Berdasarkan Rentang Harga dengan Binary Search Tree: Traversal Pohon Biner (Preorder/Inorder/Postorder) Iteratif vs Rekursif

**Mata Kuliah:** Analisis Kompleksitas Algoritma (CAK2BAB2) · BS1SE-49-REG-03  
**Studi Kasus:** E-Commerce & Retail · Amazon Products Dataset 2023

## Anggota Kelompok

| NIM | Nama Lengkap |
|-----|--------------|
| `103022500100` | Diah Fita Loka |
| `103022500075` | Lachaesha Fitri Maharani |

## 1. Deskripsi Studi Kasus

Toko online seperti Amazon memiliki jutaan produk, dan pembeli sering memfilter berdasarkan rentang harga (misalnya \$20–\$50). Pada proyek ini data produk disusun ke dalam **Binary Search Tree (BST) dengan harga sebagai kunci**. Karena kunci BST terurut, **traversal inorder menghasilkan produk terurut menaik menurut harga**, sehingga hasil pencarian rentang harga langsung tampil rapi tanpa perlu menyortir lagi.

- **Dataset:** [Amazon Products Dataset 2023 (1,4 juta produk)](https://www.kaggle.com/datasets/asaniczka/amazon-products-dataset-2023-1-4m-products), file `amazon_products.csv`.
- **Kolom yang dipakai:** `asin`, `title`, `price` (produk dengan harga ≤ 0 dibuang).
- **Data uji:** diambil dari dataset asli lewat sampling acak untuk `n` kecil, dan bootstrap (pengambilan dengan pengembalian) bila `n` melebihi jumlah data valid.

## 2. Deskripsi Algoritma

Algoritma: **traversal pohon biner** dalam tiga urutan, masing-masing dalam versi rekursif dan iteratif.

| Traversal | Urutan kunjungan | Kegunaan pada studi kasus |
|-----------|------------------|---------------------------|
| Inorder | kiri → node → kanan | Daftar produk terurut menurut harga; dipakai untuk pencarian rentang harga |
| Preorder | node → kiri → kanan | Menyalin/menyimpan struktur pohon |
| Postorder | kiri → kanan → node | Menghapus/membebaskan pohon (anak sebelum induk) |

- **Versi rekursif:** fungsi memanggil dirinya pada anak kiri dan kanan; basis rekursi adalah node `null`.
- **Versi iteratif:** rekursi diganti **stack eksplisit**. Inorder memakai penunjuk `cur` yang turun ke kiri sambil mendorong node ke stack; preorder mendorong anak kanan lalu kiri; postorder memakai penunjuk `last` untuk mengetahui anak kanan sudah dikunjungi.
- **Relevansi:** pencarian rentang harga membutuhkan setiap produk diperiksa terhadap batas `[min, max]` sambil menjaga urutan harga. Inorder memberikan keduanya sekaligus. Versi rekursif ringkas dan mudah dibaca, sedangkan versi iteratif tidak dibatasi kedalaman *call stack* sehingga lebih aman untuk pohon yang dalam (miring).

Semua algoritma ditulis sendiri; tidak ada fungsi sort/pencarian bawaan yang dipakai pada algoritma maupun pengukuran. Pada pohon, kunci pembanding adalah `(harga, nomor urut)` agar produk berharga sama tidak membentuk rantai panjang.

## 3. Cara Menjalankan

Tidak perlu instalasi (HTML + JavaScript murni).

```bash
git clone <url-repo-anda>
cd <nama-repo>/src
# opsi 1: buka langsung index.html di browser
# opsi 2: jalankan server lokal
python -m http.server 8000     # lalu buka http://localhost:8000
```

## 4. Tangkapan Layar Aplikasi

![Halaman utama dan muat dataset](screenshots/01-dataset.png)  
*Bagian 1: pemuatan `amazon_products.csv` dengan batas 10.000 baris; 9.816 produk berharga valid siap dipakai.*

![Hasil pencarian rentang harga](screenshots/02-pencarian.png)  
*Bagian 2: pencarian rentang \$20–\$50 pada `n = 10.000` (iteratif), menghasilkan 5.420 produk dengan waktu traversal 1,000 ms (50 teratas ditampilkan terurut harga).*

## 5. Grafik Perbandingan Running Time

> Pengukuran memakai `performance.now()`, hanya pada proses traversal, median dari 5 pengulangan setelah satu kali pemanasan.

- **Ukuran masukan:** 100, 1.000, 5.000, 10.000, 50.000, 100.000.
- **Skenario:** pohon acak/seimbang (kasus terbaik & rata-rata, tinggi ≈ log n) dan pohon miring (kasus terburuk, tinggi = n, `n ≤ 5.000` agar rekursi tidak melewati batas stack browser).

| Grafik | File | Catatan |
|--------|------|---------|
| Inorder, pohon acak | ![Inorder, pohon acak](screenshots/grafik-inorder-acak.png) | Tersedia (dari sesi sebelumnya) |
| Inorder, pohon miring | ![Inorder, pohon miring](screenshots/grafik-inorder-miring.png) | `n ≤ 5.000`, kedua kurva mendekati `0,00 ms` |
| Preorder (pohon miring) | ![Preorder](screenshots/grafik-preorder.png) | `n ≤ 5.000`, kedua kurva mendekati `0,00 ms` |
| Postorder (pohon miring) | ![Postorder](screenshots/grafik-postorder.png) | `n ≤ 5.000`, iteratif naik ke ~`0,10 ms` pada `5k` |


**Tabel hasil (isi dari aplikasi):**

| n | Iteratif (ms) | Rekursif (ms) |
|---|---------------|---------------|
| 100 | | |
| 1.000 | | |
| 5.000 | | |
| 10.000 | | |
| 50.000 | | |
| 100.000 | | |

## 6. Kelas Kompleksitas

| Algoritma | Waktu (best / average / worst) | Memori tambahan |
|-----------|-------------------------------|-----------------|
| Preorder/Inorder/Postorder rekursif | Θ(n) | O(h): O(log n) pohon seimbang, O(n) pohon miring |
| Preorder/Inorder/Postorder iteratif | Θ(n) | O(h) untuk stack eksplisit |

**Analisis rekursif.** Misalkan subtree kiri berukuran `k`, maka  
`T(n) = T(k) + T(n−k−1) + c`, `T(0) = d`.  
Dengan substitusi `T(n) = (c+d)n + d` terbukti `T(n) = Θ(n)`, siapa pun nilai `k`. Jadi bentuk pohon tidak mengubah kelas waktu.

**Analisis iteratif.** Setiap node didorong ke stack tepat satu kali dan dikeluarkan tepat satu kali, sehingga jumlah operasi stack ≤ 2n dan `T(n) = Θ(n)`. Operasi pencarian rentang menambah satu perbandingan konstan per node, jadi tetap `Θ(n)`.

## 7. Analisis Perbandingan

> Tulis setelah data benchmark terkumpul. Poin yang perlu dibahas:

1. **Pertumbuhan waktu:** apakah grafik kedua algoritma linear terhadap `n`? Cek kolom waktu per elemen (µs/n); nilainya seharusnya kira-kira konstan. Sesuaikan dengan `Θ(n)`.
2. **Iteratif vs rekursif:** bandingkan konstanta. Rekursif memiliki overhead pemanggilan fungsi dan *stack frame*, iteratif mengelola array stack sendiri. Selisihnya hanya faktor konstan, bukan beda kelas.
3. **Pohon acak vs miring:** waktu tetap linear, tetapi pohon miring membutuhkan memori stack O(n). Laporkan apakah rekursif gagal (stack overflow) pada `n` tertentu sedangkan iteratif tetap berjalan.
4. **Ketiga traversal:** apakah preorder, inorder, dan postorder berwaktu serupa (semua mengunjungi `n` node sekali)?
5. **Noise pengukuran:** JIT, *garbage collection*, dan cache CPU; jelaskan mengapa dipakai median dan pemanasan.
6. **Kesimpulan:** kapan memilih rekursif (kode ringkas, pohon seimbang) dan kapan iteratif (pohon bisa sangat dalam).

**Catatan relevansi:** traversal menyentuh seluruh node (`Θ(n)`). Jika hanya butuh rentang harga, pencarian BST dengan pemangkasan subtree bisa mencapai `O(h + k)`, tetapi itu algoritma berbeda dan di luar cakupan perbandingan ini.

## 8. Referensi

1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., Stein, C. *Introduction to Algorithms*, 4th ed. MIT Press, 2022 (Bab 12: Binary Search Trees).
2. Levitin, A. *Introduction to the Design and Analysis of Algorithms*, 3rd ed. Pearson, 2012.
3. Asaniczka. *Amazon Products Dataset 2023 (1.4M Products)*. Kaggle. https://www.kaggle.com/datasets/asaniczka/amazon-products-dataset-2023-1-4m-products
4. MDN Web Docs. *Performance.now()*. https://developer.mozilla.org/en-US/docs/Web/API/Performance/now
