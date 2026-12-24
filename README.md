# Modul 2 — Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan praktikum Python tentang **string** (teks). Materi ini dibuat untuk membantu memahami cara menyimpan, memeriksa, memotong, mengubah, dan menampilkan teks.

## Persiapan dan cara menjalankan

1. Pastikan Python 3 sudah terpasang.
2. Buka terminal di folder `Modul2_LisaBJ`.
3. Jalankan file yang ingin dipelajari, misalnya:

   ```powershell
   py .\String.py
   py .\Latihan1.py
   ```

Program-program di folder ini merupakan contoh mandiri. Jalankan satu file pada satu waktu. Beberapa program meminta masukan melalui terminal dengan `input()`. Tidak ada paket tambahan yang perlu dipasang untuk contoh-contoh ini.

## Konsep yang dipelajari

### Dasar string

String adalah urutan karakter yang ditulis di antara tanda kutip tunggal atau ganda, misalnya `"Python"` atau `'Halo'`. Nilai yang dibaca dengan `input()` juga berupa string.

- `print(nilai)` menampilkan nilai ke terminal.
- `len(teks)` menghitung jumlah karakter, termasuk spasi.
- `teks[0]` mengambil karakter pertama karena indeks dimulai dari nol.
- `teks[awal:akhir]` mengambil sebagian string. Indeks `akhir` tidak ikut diambil.
- `teks_a + teks_b` menggabungkan string; `teks * jumlah` mengulanginya.
- `"kata" in teks` memeriksa apakah teks mengandung `"kata"` dan menghasilkan `True` atau `False`.

### Metode string

Metode string menghasilkan nilai baru; umumnya metode tersebut tidak mengubah string asal.

| Operasi | Kegunaan | Contoh file |
| --- | --- | --- |
| `.upper()`, `.lower()`, `.swapcase()` | Mengubah huruf menjadi kapital, kecil, atau kebalikannya | `StringUpperCase.py`, `StringLowerCase.py`, `StringReverseCase.py` |
| `.find(teks)` | Mencari posisi kemunculan pertama; menghasilkan `-1` jika tidak ditemukan | `StringFind.py` |
| `.count(teks)` | Menghitung kemunculan teks/karakter | `StringCount.py` |
| `.replace(lama, baru)` | Mengganti bagian string | `StringReplace.py` |
| `.strip()`, `.lstrip()`, `.rstrip()` | Menghapus spasi di kedua ujung, ujung kiri, atau ujung kanan | `StringStrip.py` |
| `.startswith(teks)`, `.endswith(teks)` | Memeriksa awalan atau akhiran string | `StringStartswith.py`, `StringEndswith.py` |
| `.split()` dan `.join()` | Memecah string menjadi list dan menyatukan item list menjadi string | `StringSplitJoin.py` |

Pemeriksaan string peka huruf besar-kecil. Misalnya, `"Python" in teks` berbeda dari `"python" in teks`.

### Format teks dan karakter khusus

Untuk menyisipkan nilai ke dalam teks, contoh-contoh menggunakan format `%s`/`%d`, `.format()`, dan f-string. Contoh:

```python
nama = "Ayu"
umur = 20
print(f"Nama saya {nama}, umur saya {umur}")
```

Karakter khusus seperti `\n` (baris baru) dan `\t` (tab) dapat digunakan di dalam string. Materi ini ditunjukkan pada `StringEscape.py` dan contoh format ada di `StringFormatSpecifiers.py`, `StringFormat.py`, serta `StringF-Strings.py`.

## Peta file

### Contoh konsep

- `String.py` — membuat variabel teks dan menampilkannya.
- `StringLEN.py`, `StringSlicing.py` — panjang dan potongan string.
- `StringCombine.py`, `StringPerkalian.py` — menggabungkan dan mengulang string.
- `StringIn.py`, `StringFind.py`, `StringCount.py` — memeriksa, mencari, dan menghitung kemunculan.
- `StringReplace.py`, `StringUpperCase.py`, `StringLowerCase.py`, `StringReverseCase.py` — mengubah isi atau kapitalisasi.
- `StringStrip.py`, `StringStartswith.py`, `StringEndswith.py` — membersihkan spasi dan memeriksa awal/akhir teks.
- `StringSplitJoin.py` — memecah string menjadi list dan menggabungkannya kembali.
- `StringFormatSpecifiers.py`, `StringFormat.py`, `StringF-Strings.py` — beberapa cara memformat teks.
- `StringEscape.py` — karakter khusus seperti baris baru dan tab.
- `ManipulasiString.py` — rangkuman berbagai operasi string dalam satu program.

### Latihan dan contoh aplikasi

- `Latihan1.py` — meminta nama dan alamat lalu menampilkannya.
- `Latihan2.py` — memeriksa huruf awal dan keberadaan kata `"Python"`.
- `Latihan3.py` — menghitung kemunculan karakter dalam kalimat.
- `Latihan4.py` — memecah kalimat dan menyatukan kata memakai tanda hubung.
- `Latihan5.py` — mengubah kapitalisasi teks.
- `Latihan6.py` — mengganti kata dalam kalimat.
- `RegisterApps.py` — contoh fungsi pendaftaran sederhana yang menggabungkan input, validasi, kondisi, dan format teks.

## Catatan saat mencoba

- Di `Latihan2.py`, masukan kosong dapat menyebabkan error karena program mengambil karakter pertama dengan `teks[0]`. Sebelum mengakses karakter pertama, periksa bahwa string tidak kosong; `.isupper()` dapat digunakan untuk memeriksa apakah karakter itu huruf kapital.
- `RegisterApps.py` adalah demonstrasi konsep, bukan sistem pendaftaran sungguhan. Program ini tidak menyimpan password, meskipun pesannya menyebut password telah tersimpan. Jangan masukkan password asli.
- File bernama `String` tanpa ekstensi `.py` bukan skrip Python yang dapat dijalankan seperti contoh lainnya.
