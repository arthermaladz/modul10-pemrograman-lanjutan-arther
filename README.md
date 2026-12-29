# Modul 10 — Magic Methods pada Python

Folder ini berisi contoh dan latihan tentang **magic methods** (metode khusus) di Python. Magic methods membantu kita mengatur perilaku objek saat memakai operasi yang sudah dikenal, seperti `+`, `==`, `len()`, dan `print()`.

## Apa itu magic methods?

Magic methods memiliki nama yang diawali dan diakhiri dua garis bawah, misalnya `__init__`. Python biasanya memanggilnya secara otomatis ketika kita melakukan sesuatu pada objek.

| Yang ditulis | Metode yang dipanggil | Kegunaan |
|---|---|---|
| Membuat objek, misalnya `Person("Adi", 35)` | `__init__` | Menyimpan nilai awal objek |
| `print(obj)` | `__str__` | Menampilkan objek dengan cara yang mudah dibaca |
| `repr(obj)` | `__repr__` | Menampilkan keterangan objek yang lebih lengkap |
| `obj1 == obj2` | `__eq__` | Menentukan kapan dua objek dianggap sama |
| `obj1 + obj2` | `__add__` | Menentukan cara menjumlahkan objek |
| `len(obj)` | `__len__` | Menentukan nilai panjang atau jumlah isi objek |

`self` merujuk pada objek yang sedang digunakan. Contohnya, pada `v1 + v2`, Python menjalankan `v1.__add__(v2)`.

## Isi folder

- `MagicMethod_init.py` — membuat objek `Person` dan mengisi nama serta umurnya.
- `MagicMethod_str.py` — membuat tampilan objek yang mudah dibaca dengan `__str__`.
- `MagicMethod_repr.py` — membuat representasi objek yang lebih terperinci dengan `__repr__`.
- `MagicMethod_eq.py` — membandingkan dua objek `Person` dengan `==`.
- `MagicMethod_add.py` — menjumlahkan koordinat dua objek `Point`.
- `MagicMethod_len.py` — membuat `len(book)` menghasilkan jumlah halaman buku.
- `Latihan_MagicMethod.py` — menggabungkan beberapa magic methods pada kelas `Rectangle`.
- `Implementasi_MagicMethods.py` — contoh penggunaan `+`, `*`, dan `len()` pada vektor.
- `StudiKasus_ImplementasiMagicMethods.py` — studi kasus penggunaan magic methods pada vektor.
- `Tugas_MagicMethod.py` — menggabungkan beberapa magic methods pada kelas `Time`.

## Cara menjalankan contoh

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```powershell
python MagicMethod_add.py
```

Di Windows, jika perintah `python` tidak dikenali, coba:

```powershell
py MagicMethod_add.py
```

Ganti `MagicMethod_add.py` dengan nama file lain yang ingin dicoba. Setiap file dapat dijalankan sendiri-sendiri.

## Urutan belajar yang disarankan

1. Mulai dari `MagicMethod_init.py` untuk memahami pembuatan objek dan `self`.
2. Pelajari `MagicMethod_str.py` dan `MagicMethod_repr.py` untuk melihat cara menampilkan objek.
3. Lanjutkan ke `MagicMethod_eq.py`, `MagicMethod_add.py`, dan `MagicMethod_len.py`.
4. Coba latihan gabungan di `Latihan_MagicMethod.py`, lalu pelajari contoh vektor dan waktu.

## Catatan

Pada contoh vektor, `len(v)` menghitung panjang vektor lalu mengubahnya menjadi bilangan bulat, sehingga bagian desimal dibuang. Pada contoh `Time`, penjumlahan membawa kelebihan detik menjadi menit dan kelebihan menit menjadi jam; jam hasilnya berputar kembali setelah 24.
