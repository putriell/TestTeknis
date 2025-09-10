# Jawaban Test Teknis
## 1. Buatlah algoritma dengan menggunakan pseudocode dan diagram alur, mengenai “Cara mengoperasikan sepeda ontel/ kayuh”

Pseudocode :
```
Naik Sepeda
Pegang Stang
Letakkan Kaki di Pedal
Kayuh Pedal ke Depan
Jaga Keseimbangan
Arahkan Stang
Jika Ingin Berhenti Maka:
  Tarik Rem
  Turunkan Kaki ke Tanah
  Turun dari Sepeda
Akhir Jika
```
Diagram Alur:
```mermaid
graph TD
    A([Mulai]) --> B[Naik Sepeda];
    B --> C[Pegang Stang];
    C --> D[Letakkan Kaki di Pedal];
    D --> E[Kayuh Pedal ke Depan];
    E --> F[Jaga Keseimbangan];
    F --> G{Ingin Berhenti?};
    G -->|Tidak| E;
    G -->|Ya| H[Tarik Rem];
    H --> I[Turunkan Kaki ke Tanah];
    I --> J[Turun dari Sepeda];
    J --> K([Selesai]);
```
## 2. Buatlah pseudocode algoritma untuk menghitung luas kulit dari bentuk gambar dibawah ini.
```
set phi = 3.14
input r
input t
Lk = 2 * phi * r * r + 2 * phi * r * t
Output "Luas Kulit tabung adalah:", Lk
```
## 3.Perhatikan potongan kode bahasa C untuk deret fibonaci berikut, ubahlah menjadi pseudocode dokumen bisnis
```
1. Mendefinisikan fungsi Fibonacci(n):
   - Jika n <= 1, maka kembalikan nilai n
   - Jika n >= 1, maka kembalikan hasil dari Fibonacci(n-1) + Fibonacci(n-2)
2. Menampilkan pesan "masukkan jumlah deret Fibonaci"
3. Pengguna memasukkan jumlah deret fibonacci yang diinginkan
3. Menampilkan pesan: "Deret Fibonacci hingga n adalah:"
4. Melakukan perulangan dari i = 0 hingga i < n:
    Menghitung nilai Fibonacci(i) dan menampilkan hasil
5. Selesai

```
