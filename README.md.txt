# Manipulasi Citra Digital Menggunakan OpenCV

## Nama Mahasiswa
Alan Sutrisno Putra

## Mata Kuliah
Pengolahan Sinyal Digital

## Deskripsi Project
Project ini merupakan implementasi berbagai teknik manipulasi citra digital menggunakan Python dan OpenCV. Eksperimen yang dilakukan meliputi pembacaan citra, konversi warna BGR ke RGB, resize citra, image blending, image negative, transformasi logaritmik, dan transformasi gamma.

## Citra yang Digunakan
1. image1.jpg
2. image2.jpg

## Library yang Digunakan
- OpenCV
- NumPy
- Matplotlib

## Cara Menjalankan Notebook

1. Clone repository:

```bash
git clone https://github.com/USERNAME/manipulasi-citra-digital.git
```

2. Masuk ke folder project:

```bash
cd manipulasi-citra-digital
```

3. Install dependency:

```bash
pip install -r requirements.txt
```

4. Jalankan notebook menggunakan Jupyter Notebook atau Google Colab.

## Struktur Folder

manipulasi-citra-digital/

├── notebook/

│ └── image_manipulation.ipynb

├── images/

│ ├── image1.jpg

│ └── image2.jpg

├── report/

│ └── laporan.pdf

├── README.md

└── requirements.txt

## Ringkasan Hasil Eksperimen

- Konversi BGR ke RGB menghasilkan tampilan warna yang sesuai pada Matplotlib.
- Resize memungkinkan dua citra memiliki ukuran yang sama sehingga dapat dilakukan blending.
- Image blending menghasilkan citra gabungan dengan tingkat dominasi berbeda sesuai nilai alpha dan beta.
- Image negative membalik intensitas pixel sehingga area terang menjadi gelap dan sebaliknya.
- Transformasi logaritmik meningkatkan detail pada area gelap.
- Transformasi gamma dapat digunakan untuk koreksi pencahayaan dengan mengubah nilai gamma.

## Kesimpulan

Manipulasi citra digital dapat dilakukan dengan operasi matematika sederhana terhadap nilai pixel. Setiap teknik memiliki tujuan dan karakteristik yang berbeda sehingga pemilihan metode harus disesuaikan dengan kondisi citra dan kebutuhan aplikasi.