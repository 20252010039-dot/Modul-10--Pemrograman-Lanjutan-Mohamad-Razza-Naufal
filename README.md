# Modul 10 - Magic Methods Python

Repository ini berisi contoh dan latihan praktikum Modul 10 tentang **magic methods** di Python. Materi ini menunjukkan cara membuat objek dari class dapat digunakan dengan operasi Python yang sudah dikenal, seperti `+`, `==`, `len()`, dan `print()`.

## Apa itu magic method?

Magic method adalah metode khusus dengan nama yang diawali dan diakhiri dua garis bawah, contohnya `__init__` dan `__add__`. Python akan memanggil metode tersebut ketika kita melakukan operasi tertentu.

Misalnya, ketika menulis `point1 + point2`, Python akan mencari metode `__add__` pada class objek tersebut.

## Isi folder

| File | Materi |
| --- | --- |
| `MagicMethod_init.py` | Menginisialisasi data objek dengan `__init__`. |
| `MagicMethod_str.py` | Mengatur teks yang mudah dibaca saat objek dicetak dengan `print()`. |
| `MagicMethod_repr.py` | Membuat representasi objek yang lebih terperinci, berguna untuk debugging. |
| `MagicMethod_eq.py` | Mengatur cara membandingkan dua objek dengan `==`. |
| `MagicMethod_add.py` | Menjumlahkan dua objek `Point` dengan `+`. |
| `MagicMethod_len.py` | Membuat `len()` bekerja pada objek `Book`. |
| `Latihan_MagicMethod.py` | Latihan gabungan menggunakan class `Rectangle`. |
| `Implementasi_MagicMethods.py` | Contoh operasi pada objek `Vector`: penjumlahan, perkalian skalar, dan panjang vektor. |
| `StudiKasus_ImplementasiMagicMethods.py` | Studi kasus operasi pada objek `Vector`. |
| `Tugas_MagicMethod.py` | Tugas membuat class `Time` dengan tampilan, perbandingan, dan penjumlahan waktu. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal pada folder ini, lalu jalankan salah satu file, misalnya:

```bash
python MagicMethod_add.py
```

Setiap file merupakan contoh yang dapat dijalankan secara terpisah. Coba juga file lain dengan mengganti nama file pada perintah tersebut.

## Contoh sederhana

Pada `MagicMethod_add.py`, class `Point` memiliki metode `__add__`:

```python
def __add__(self, other):
    return Point(self.x + other.x, self.y + other.y)
```

Jika `point1` bernilai `(1, 2)` dan `point2` bernilai `(3, 4)`, maka:

```python
result = point1 + point2
```

Hasilnya adalah objek `Point` baru dengan nilai `(4, 6)`. `self` merujuk ke objek di sebelah kiri operator, sedangkan `other` merujuk ke objek di sebelah kanan.

## Ringkasan metode

| Metode | Dipanggil ketika |
| --- | --- |
| `__init__` | Objek baru dibuat. |
| `__str__` | Objek diubah menjadi teks untuk dibaca, misalnya oleh `print()`. |
| `__repr__` | Python membutuhkan representasi objek yang lebih terperinci. |
| `__eq__` | Dua objek dibandingkan dengan `==`. |
| `__add__` | Objek dijumlahkan dengan `+`. |
| `__len__` | `len(objek)` dipanggil. |

## Catatan untuk pemula

- `self` berarti objek yang sedang menjalankan metode.
- Beberapa contoh mengasumsikan nilai yang diberikan sesuai dengan jenis objeknya; belum semua kemungkinan masukan ditangani.
- Pada contoh `Vector`, panjang dihitung sebagai bilangan bulat, sehingga bagian desimal hasil perhitungan dihilangkan.
- Contoh `Vector` pada file implementasi dan studi kasus menggunakan konsep yang sama agar bisa dipelajari secara terpisah.
