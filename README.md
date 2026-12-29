# Praktikum Pemrograman Dasar Lanjutan dengan Python

Kumpulan materi, contoh program, latihan, studi kasus, dan tugas praktikum Python dari Modul 1 sampai Modul 14. Project ini ditujukan untuk mahasiswa yang sedang mempelajari dasar pemrograman lanjutan dan konsep pemrograman berorientasi objek (OOP).

Repositori tujuan: [SastaNia23/modul1-pemograman-dasar-lanjutan-sasta-](https://github.com/SastaNia23/modul1-pemograman-dasar-lanjutan-sasta-)

## Materi yang Dipelajari

| Modul | Folder | Topik |
| --- | --- | --- |
| 1 | `Modul1_Sasta` | Fungsi, parameter, `return`, `*args`, serta variabel lokal dan global |
| 2 | `Modul2_Sasata` | String, slicing, pemformatan teks, dan latihan manipulasi string |
| 3 | `Modul3_Sasta` | Membaca, menulis, menambahkan, mengganti nama, dan menghapus file |
| 4 | `Modul4_Sasta` | Modul dan paket Python, impor, PIP, `math`, `datetime`, dan `requests` |
| 5 | `Modul5_Sasta` | Tipe data, konversi tipe (*casting*), koleksi, dan penanganan error |
| 6 | `Modul6_Sasta` | Paradigma prosedural dan fungsional, pengenalan class dan objek |
| 7 | `Modul7_Sasta` | Inheritance, `super()`, method overriding, dan polymorphism |
| 8 | `Modul8_Sasta` | Enkapsulasi, access modifier, validasi, dan `@property` |
| 9 | `Modul9_Sasta` | Operator overloading pada vektor, bilangan kompleks, dan pecahan |
| 10 | `Modul10_Sasta` | Magic/dunder methods seperti `__init__`, `__str__`, `__eq__`, dan `__add__` |
| 11 | `Modul11_Sasta` | Siklus hidup objek dan destruktor `__del__` |
| 12 | `Modul12_Sasta` | Multiple inheritance, inheritance bertingkat, dan MRO |
| 13 | `Modul13_Sasta` | Variabel class (statis) dan variabel instance |
| 14 | `Modul14_Sasta` | `@classmethod`, `@staticmethod`, dan pengelolaan data class |

Setiap folder berisi contoh-contoh kecil yang membahas konsep tertentu, serta beberapa latihan interaktif dan studi kasus. Mulailah dari Modul 1 dan lanjutkan secara berurutan.

## Struktur Project

```text
.
├── Modul1_Sasta/
├── Modul2_Sasata/
├── Modul3_Sasta/
├── Modul4_Sasta/
│   └── my_package/
├── Modul5_Sasta/
├── Modul6_Sasta/
├── Modul7_Sasta/
├── Modul8_Sasta/
├── Modul9_Sasta/
├── Modul10_Sasta/
├── Modul11_Sasta/
├── Modul12_Sasta/
├── Modul13_Sasta/
├── Modul14_Sasta/
├── asset/
├── requirements.txt
└── README.md
```

## Persiapan

Gunakan Python 3.12 atau lebih baru. Disarankan menjalankan program melalui terminal VS Code agar program yang menggunakan `input()` dapat menerima masukan.

Buka terminal di folder utama project, lalu buat virtual environment dan pasang dependensi:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Paket eksternal yang tercantum di `requirements.txt` adalah `requests`. Paket ini digunakan oleh contoh request web di Modul 4; contoh tersebut memerlukan koneksi internet. Program lain umumnya hanya memakai Python standard library.

## Menjalankan Program

Jalankan file dari terminal. Contoh:

```powershell
python Modul1_Sasta\FungsiPython.py
python Modul4_Sasta\main.py
python Modul14_Sasta\TUGAS2.py
```

Untuk file dengan tanda kurung pada namanya, gunakan tanda kutip di PowerShell:

```powershell
python "Modul5_Sasta\CastingInt().py"
```

Skrip yang meminta masukan akan menunggu pengguna mengetik di terminal. Di Modul 4, program yang mengimpor modul atau paket lokal seperti `main.py` dan `main_package.py` paling mudah dijalankan dari folder `Modul4_Sasta`.

## Catatan Sebelum Menjalankan

- Beberapa program bersifat interaktif dan meminta masukan melalui `input()`.
- Contoh pada Modul 3 dapat membuat, menimpa, mengganti nama, atau menghapus file. Periksa kode dan nama file yang digunakan sebelum menjalankannya.
- Contoh Modul 11 menulis file seperti `output.txt` untuk memperagakan pengelolaan file.
- Contoh-contoh ini dibuat untuk pembelajaran. Validasi input dan keamanan pada program latihan belum tentu cukup untuk digunakan pada aplikasi produksi.

## Saran Belajar

1. Buka satu file Python dan baca komentar serta nama variabelnya.
2. Jalankan program, lalu cocokkan masukan dengan hasil yang tampil.
3. Ubah satu nilai atau argumen, jalankan kembali, dan amati perbedaannya.
4. Coba jelaskan alurnya dengan kata-kata sendiri: data masuk, proses yang dilakukan, lalu hasilnya.

