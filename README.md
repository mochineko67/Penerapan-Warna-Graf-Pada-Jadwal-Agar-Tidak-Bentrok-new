# Penjadwal Ujian

Alat web sederhana untuk menyusun jadwal ujian dengan pewarnaan graf (algoritma Welsh-Powell). Mata kuliah yang punya mahasiswa sama dipisah ke sesi ujian yang berbeda. Tampilan menyesuaikan layar Windows maupun HP, dan mengikuti mode terang atau gelap perangkat.

Tanpa framework dan tanpa proses build. Seluruh kode ada di satu file: `index.html`.

## Cara memakai

1. Unduh atau clone repo ini.
2. Buka `index.html` di peramban (dobel klik di Windows).
3. Ketuk mata kuliah untuk menandainya. Tanda muncul di graf dan di daftar sesi ujian.

## Mengganti data

Buka `index.html`, lalu ubah tiga objek di dekat awal bagian `<script>`:

- `matkul`: kode dan nama mata kuliah.
- `peserta`: daftar mahasiswa tiap mata kuliah. Dua mata kuliah dianggap bentrok jika punya minimal satu mahasiswa yang sama.
- `pos`: posisi tiap simpul pada graf, dalam bentuk `[x, y]`. Nilai `y` yang lebih besar berada lebih ke atas.

Setiap mata kuliah baru perlu ditambahkan ke ketiga objek tersebut.

## Cara kerja

1. Bangun graf: tiap mata kuliah menjadi simpul, dan dua simpul dihubungkan jika punya peserta yang sama.
2. Urutkan simpul dari derajat terbesar.
3. Warnai satu warna demi satu warna: ambil simpul pertama yang belum berwarna, lalu beri warna yang sama ke simpul lain yang tidak bertetangga dengan simpul bernomor warna itu.
4. Setiap warna menjadi satu sesi ujian.

## Menayangkan lewat GitHub Pages

1. Unggah `index.html` dan `README.md` ke repo GitHub.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Simpan. Beberapa menit kemudian halaman bisa dibuka di `https://<username>.github.io/<nama-repo>/`.
