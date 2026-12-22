# Modul 4 — Modul, Package, dan PIP

Kumpulan program praktikum Python untuk mempelajari cara menggunakan modul bawaan, membuat modul dan package sendiri, serta memakai package tambahan.

## Tujuan pembelajaran

Setelah mempelajari program-program di folder ini, diharapkan dapat:

- mengenali tipe data dasar Python;
- mengimpor modul dan menggunakan alias;
- membagi fungsi ke beberapa file agar dapat digunakan kembali;
- membuat dan menggunakan package sederhana;
- menggunakan modul bawaan `math` dan `datetime`;
- memasang serta menggunakan package eksternal dengan `pip`;
- membaca input, memvalidasi nilai, dan menangani error sederhana.

## Isi folder

| File/folder | Materi |
| --- | --- |
| `ContohTipeData.py` | Contoh variabel bertipe `int`, `float`, `str`, dan `bool`. |
| `matematika.py` | Modul buatan sendiri berisi fungsi tambah, kurang, kali, dan bagi. |
| `main.py` | Kalkulator yang mengimpor `matematika.py`, menerima input, dan memilih operasi. |
| `AliasingModul.py` | Mengimpor `matematika` dengan alias `m`. |
| `ImportModul_BuiltIn.py` | Contoh menggunakan fungsi akar kuadrat dari `math`. |
| `ImportModul_math.py` | Contoh fungsi matematika seperti akar kuadrat, pangkat, sinus, cosinus, dan logaritma. |
| `LatihanImportMath.py` | Latihan input untuk akar kuadrat, sinus, dan faktorial. |
| `PaketModulBawaan.py` | Contoh menggunakan `datetime` dan konstanta `math.pi`. |
| `LatihanImportDateTime.py` | Menampilkan tanggal/waktu dan menghitung selisih hari dari tanggal yang dimasukkan. |
| `my_package/` | Package lokal berisi `modul1.py` dan `__init__.py`. |
| `main_package.py` | Mengimpor package lokal dan memanggil fungsi salam. |
| `expl.py` | Contoh pendekatan Newton–Raphson untuk memperkirakan akar kuadrat. |
| `InstalPaketPIP.py` | Contoh menggunakan `requests` untuk mengirim HTTP GET ke API GitHub. |
| `TestRequest.py` | Contoh HTTP GET ke situs web dan membaca status serta isi respons. |

> Catatan: `InstalPaketPIP.py` memperlihatkan penggunaan package `requests`; perintah pemasangan package dijalankan di terminal, bukan di dalam file tersebut.

## Konsep penting

### Modul dan impor

Modul adalah file Python (`.py`) yang dapat digunakan dari file Python lain. Contohnya:

```python
import matematika

hasil = matematika.tambah(5, 7)
```

`import matematika` memuat modul, sedangkan `matematika.tambah(...)` memanggil fungsi dari modul itu. Alias memberi nama pendek:

```python
import matematika as m

hasil = m.tambah(5, 7)
```

### Fungsi

Fungsi dibuat dengan `def`. Parameter menerima nilai yang diberikan saat fungsi dipanggil, dan `return` mengirimkan hasil kembali:

```python
def tambah(a, b):
    return a + b
```

### Package

Package adalah folder untuk mengelompokkan modul. Di sini, `my_package/modul1.py` menyediakan fungsi `halo()`, yang dipanggil oleh `main_package.py`.

### Menangani input dan error

`main.py` mengubah input menjadi angka dengan `float()`. Blok `try`/`except ValueError` menangani masukan yang bukan angka sehingga program dapat meminta masukan lagi. Percabangan `if`/`elif` memilih operasi kalkulator.

### Modul bawaan dan package tambahan

- `math` menyediakan operasi dan konstanta matematika. Fungsi `sin()` dan `cos()` menggunakan sudut dalam radian; `math.radians()` dapat mengubah derajat ke radian.
- `datetime` menyediakan objek tanggal dan waktu. Mengurangkan dua tanggal menghasilkan selang waktu.
- `requests` adalah package tambahan untuk mengirim permintaan HTTP. Program yang menggunakannya membutuhkan package tersebut dan koneksi internet.

## Persiapan

Pastikan Python sudah terpasang dan dapat dipanggil dari PowerShell:

```powershell
python --version
```

### Memasang `requests`

Jalankan perintah berikut di terminal:

```powershell
python -m pip install requests
```

Package ini hanya diperlukan untuk `InstalPaketPIP.py` dan `TestRequest.py`.

## Menjalankan program

Buka terminal di folder `Modul4_Ridho`, lalu jalankan file yang ingin dipelajari. Contoh:

```powershell
python main.py
python AliasingModul.py
python main_package.py
python LatihanImportMath.py
```

Saat menjalankan `main.py`, program meminta pilihan operasi dan dua angka. Contoh interaksi:

```text
Pilih operasi:
1. Tambah
2. Kurang
3. Kali
4. Bagi
Masukkan pilihan Anda (1/2/3/4):
```

Jalankan program satu per satu karena beberapa file menunggu input dari pengguna. `InstalPaketPIP.py` dan `TestRequest.py` mengakses internet. Tanggal yang tidak valid, akar kuadrat bilangan negatif, atau faktorial negatif dapat menghasilkan error pada contoh latihan yang belum memvalidasi kondisi tersebut.

## Urutan belajar yang disarankan

1. Mulai dari `ContohTipeData.py`.
2. Pelajari fungsi dalam `matematika.py`, kemudian lihat cara penggunaannya di `AliasingModul.py` dan `main.py`.
3. Coba `my_package/modul1.py` bersama `main_package.py`.
4. Pelajari contoh `math` dan `datetime`.
5. Setelah memahami impor, pelajari penggunaan `requests` dan kebutuhan koneksi internetnya.
