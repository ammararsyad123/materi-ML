# 3. Nearest Neighbor (2026)

> Sumber: `3. Nearest Neighbor_2026.pdf` — 29 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/03-nearest-neighbor-2026/slide-01.jpg)

Machine Learning
Nearest Neighbors
Ali Ridho Barakbah
Tita Karlita
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/03-nearest-neighbor-2026/slide-02.jpg)

Konten
• Nearest Neighbor
• Algoritma 1-NN
• Algoritma k-NN

---

## Slide 3

![Slide 3](images/03-nearest-neighbor-2026/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/03-nearest-neighbor-2026/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami klasifikasi menggunakan k-NN
• Mampu menerapkan k-NN

---

## Slide 5

![Slide 5](images/03-nearest-neighbor-2026/slide-05.jpg)

K-Nearest Neighbor (k-NN)
Ide dasar:
•

KNN mengklasifikasikan (atau memprediksi) sebuah data baru berdasarkan
kemiripannya dengan data-data yang sudah ada (data berlabel).

•

Menyimpan semua data training, lalu saat ada data baru, dia mencari K
tetangga terdekat dan mengambil keputusan berdasarkan mayoritas
tetangga tersebut.

•

KNN sering disebut lazy learner — tidak ada proses "training" yang berat,
semua kerja beratnya terjadi saat prediksi.

---

## Slide 6

![Slide 6](images/03-nearest-neighbor-2026/slide-06.jpg)

Nama lain dari k-NN
• lazy algorithm
• memory-based
• instance-based
• exemplar-based
• case-based
• experience-based

---

## Slide 7

![Slide 7](images/03-nearest-neighbor-2026/slide-07.jpg)

Jenis k-NN
• 1-NN
• Pengklasifikasikan dilakukan terhadap 1 labeled data terdekat
• k= 1

• k-NN
• Pengklasifikasikan dilakukan terhadap k labeled data terdekat
• k>1

---

## Slide 8

![Slide 8](images/03-nearest-neighbor-2026/slide-08.jpg)

Cara Kerja (Step by Step)
1. Tentukan nilai K — berapa jumlah tetangga terdekat yang
mau dipertimbangkan (misal K=3, K=5)
2. Hitung jarak dari data baru ke semua data training. Metrik
jarak paling umum:
a. Euclidean distance: √Σ(xᵢ - yᵢ)² — paling sering dipakai
b. Manhattan distance: Σ|xᵢ - yᵢ|
c. Minkowski distance: generalisasi dari keduanya
3. Urutkan data training berdasarkan jarak terkecil ke terbesar
4. Ambil K data terdekat
5. Voting/Rata-rata:
a. Untuk klasifikasi: ambil kelas mayoritas dari K tetangga
b. Untuk regresi: ambil rata-rata nilai dari K tetangga

---

## Slide 9

![Slide 9](images/03-nearest-neighbor-2026/slide-09.jpg)

Diagram menggambarkan proses inti KNN:
• Titik abu-abu di tengah adalah data baru yang ingin
diklasifikasikan
• Lingkaran putus-putus menandai batas K=3 tetangga
terdekat
• Di dalam lingkaran ada 1 titik Kelas A (teal) dan 2 titik
Kelas B (coral)
• Karena mayoritas tetangga terdekat berasal dari Kelas
B, titik baru diprediksi masuk Kelas B
Perhatikan:
• Titik teal yang terletak dekat gerombolan coral — itu
contoh outlier.
• Jika pakai K=1, prediksi bisa salah (ikut outlier tersebut
jadi Kelas A).
• Tapi dengan K=3, suara mayoritas tetap benar
mengarah ke Kelas B.
• Ini kenapa pemilihan nilai K itu penting: K terlalu kecil
rentan terhadap noise seperti outlier ini.

---

## Slide 10

![Slide 10](images/03-nearest-neighbor-2026/slide-10.jpg)

Coba ubah dari K=1 sampai K=11.
Yang menarik untuk diperhatikan:
• K=1: prediksi cuma ikut satu titik terdekat — di
sini kebetulan titik biru (outlier), jadi hasilnya
bisa salah/menyesatkan
• K=3 sampai K=5: prediksi lebih stabil karena
mempertimbangkan lebih banyak "suara“
• K terlalu besar (mendekati 11): prediksi mulai
condong ke kelas yang jumlah titiknya lebih
banyak secara keseluruhan, bukan yang benarbenar dekat dengan titik baru — di sinilah
bahaya underfitting

prediksi: kelas a
suara terdekat (k=11): 6 kelas a, 5 kelas b

Ini menggambarkan langsung kenapa memilih K
yang tepat itu trade-off penting dalam KNN.

---

## Slide 11

![Slide 11](images/03-nearest-neighbor-2026/slide-11.jpg)

Algoritma 1-NN
• Hitung jarak antara data baru ke setiap labeled data
• Tentukan 1 labeled data yang mempunyai jarak yang paling
minimal
• Klasifikasikan data baru ke dalam labeled data tersebut

---

## Slide 12

![Slide 12](images/03-nearest-neighbor-2026/slide-12.jpg)

Contoh kasus 2:

Pengenalan untuk menentukan
seseorang itu mempunyai hipertensi atau tidak
Umur

Kegemukan

Hipertensi

muda

gemuk

Tidak

muda

sangat gemuk

Tidak

paruh baya

gemuk

Tidak

paruh baya

terlalu gemuk

Ya

tua

terlalu gemuk

Ya

tua

sangat gemuk

?

data
baru

---

## Slide 13

![Slide 13](images/03-nearest-neighbor-2026/slide-13.jpg)

Penyelesaian dengan 1-NN
Kegemukan
terlalu
gemuk

hipertensi

tidak
yang paling dekat

sangat
gemuk
gemuk

muda

paruh baya

tua

Umur

---

## Slide 14

![Slide 14](images/03-nearest-neighbor-2026/slide-14.jpg)

Kegemukan
terlalu
gemuk

hipertensi

tidak

sangat
gemuk
gemuk

muda

paruh baya

tua

Umur

---

## Slide 15

![Slide 15](images/03-nearest-neighbor-2026/slide-15.jpg)

Algoritma k-NN
• Tentukan k
• Hitung jarak antara data baru ke setiap labeled data
• Tentukan k labeled data yang mempunyai jarak yang paling minimal
• Klasifikasikan data baru ke dalam labeled data yang mayoritas

---

## Slide 16

![Slide 16](images/03-nearest-neighbor-2026/slide-16.jpg)

Penyelesaian dengan k-NN
(misalnya k=3)

Kegemukan

terlalu
gemuk

hipertensi

tidak

sangat
gemuk

3 labeled
data yang
paling dekat

gemuk

muda

paruh baya

tua

Umur

---

## Slide 17

![Slide 17](images/03-nearest-neighbor-2026/slide-17.jpg)

Kegemukan
terlalu
gemuk

hipertensi

tidak

sangat
gemuk
gemuk

muda

paruh baya

tua

Umur

---

## Slide 18

![Slide 18](images/03-nearest-neighbor-2026/slide-18.jpg)

Hal-Hal Penting yang Perlu Dipahami
Memilih nilai K itu krusial:
•

K terlalu kecil (misal K=1)

→ sangat sensitif terhadap noise/outlier, mudah overfitting

•

K terlalu besar

→ keputusan jadi terlalu general, bisa underfitting, dan komputasi

lebih berat

Biasanya dicoba beberapa nilai K lalu divalidasi (misal pakai cross-validation), dan disarankan pakai
angka ganjil untuk klasifikasi biner (menghindari seri suara)

---

## Slide 19

![Slide 19](images/03-nearest-neighbor-2026/slide-19.jpg)

Wajib melakukan Normalisasi/scaling Data
• Karena KNN berbasis jarak
• Fitur dengan skala besar (misal gaji dalam jutaan) akan
mendominasi fitur dengan skala kecil (misal usia).
• Solusinya pakai normalisasi (min-max) atau standarisasi (zscore) sebelum menghitung jarak.

---

## Slide 20

![Slide 20](images/03-nearest-neighbor-2026/slide-20.jpg)

Keuntungan
• Simpel dan mudah dipahami
• Tidak butuh asumsi tentang distribusi data
• Bisa dipakai untuk klasifikasi maupun regresi

---

## Slide 21

![Slide 21](images/03-nearest-neighbor-2026/slide-21.jpg)

Kelemahan
•

Lambat saat prediksi jika data besar (harus hitung jarak ke semua titik)

•

Sensitif terhadap fitur yang tidak relevan/noise

•

Butuh banyak memori (simpan semua data training)

•

Kurang bagus untuk data berdimensi tinggi ("curse of dimensionality")

---

## Slide 22

![Slide 22](images/03-nearest-neighbor-2026/slide-22.jpg)

Bagaimana cara memilih k terbaik?
Memilih nilai K terbaik adalah proses eksperimen sistematis, bukan asal tebak. jangan pilih K secara manual
berdasarkan feeling — selalu validasi dengan data test/validation yang terpisah dari data training. Berikut
cara-cara yang biasa dipakai:
1. Metode Elbow / Validasi Silang (Paling Umum)
Cara paling andal: coba banyak nilai K (misal K=1 sampai K=30), hitung tingkat error (atau akurasi) untuk
masing-masing menggunakan cross-validation, lalu plot hasilnya. Biasanya kurvanya berbentuk seperti ini:

"siku"/elbow

Terlihat pola khasnya:
• error tinggi saat K kecil (overfitting/sensitif
noise)
• turun sampai titik minimum (di grafik ini
sekitar K=13, disebut "siku"/elbow)
• lalu naik lagi saat K terlalu besar
(underfitting).
• Pilihlah K di titik minimum itu.

---

## Slide 23

![Slide 23](images/03-nearest-neighbor-2026/slide-23.jpg)

Bagaimana cara memilih k terbaik?
Memilih nilai K terbaik adalah proses eksperimen sistematis, bukan asal tebak. jangan pilih K secara
manual berdasarkan feeling — selalu validasi dengan data test/validation yang terpisah dari data
training. Berikut cara-cara yang biasa dipakai:

2. Aturan Praktis sebagai Titik Awal
a. K = √n, di mana n adalah jumlah data training. Kalau punya 400 data, coba mulai dari K≈20.
b. Gunakan angka ganjil untuk klasifikasi biner (2 kelas), supaya tidak ada suara seri 50-50.
c. Untuk klasifikasi multi-kelas, pastikan K bukan kelipatan jumlah kelas (menghindari seri).

---

## Slide 24

![Slide 24](images/03-nearest-neighbor-2026/slide-24.jpg)

Bagaimana cara memilih k terbaik?
Memilih nilai K terbaik adalah proses eksperimen sistematis, bukan asal tebak. jangan pilih K secara
manual berdasarkan feeling — selalu validasi dengan data test/validation yang terpisah dari data
training. Berikut cara-cara yang biasa dipakai:

3. Pertimbangkan Trade-off Bias-Variance
K kecil

K besar

Variance tinggi (sensitif noise/outlier)

Bias tinggi (terlalu general)

Batas keputusan tidak rata (jagged)

Batas keputusan terlalu halus

Cepat dihitung

Lambat dihitung (banyak jarak dibandingkan)

Risiko overfitting

Risiko underfitting

---

## Slide 25

![Slide 25](images/03-nearest-neighbor-2026/slide-25.jpg)

Bagaimana cara memilih k terbaik?
Memilih nilai K terbaik adalah proses eksperimen sistematis, bukan asal tebak. jangan
pilih K secara manual berdasarkan feeling — selalu validasi dengan data
test/validation yang terpisah dari data training. Berikut cara-cara yang biasa dipakai:

4. Teknik Cross-Validation yang Umum Dipakai
a.

K-fold cross-validation: bagi data jadi beberapa lipatan, uji tiap nilai K secara
bergantian, ambil rata-rata performa
b. Grid search: kombinasikan dengan pencarian parameter lain (misal jenis
metrik jarak) secara otomatis, biasanya pakai GridSearchCV di scikit-learn

---

## Slide 26

![Slide 26](images/03-nearest-neighbor-2026/slide-26.jpg)

Bagaimana cara memilih k terbaik?
Memilih nilai K terbaik adalah proses eksperimen sistematis, bukan asal tebak. jangan
pilih K secara manual berdasarkan feeling — selalu validasi dengan data test/validation
yang terpisah dari data training. Berikut cara-cara yang biasa dipakai:

5. Pertimbangan Praktis Lain

a. Ukuran dataset:
a. dataset kecil → K kecil sudah cukup representatif
b. dataset besar → bisa pakai K lebih besar tanpa takut kehilangan detail lokal
b. Tingkat noise data: data noisy → cenderung butuh K lebih besar supaya lebih
stabil terhadap outlier
c. Distribusi kelas: kalau kelasnya tidak seimbang (imbalanced), K besar bisa bias ke
kelas mayoritas — mungkin perlu weighted KNN (tetangga lebih dekat punya
bobot suara lebih besar)

---

## Slide 27

![Slide 27](images/03-nearest-neighbor-2026/slide-27.jpg)

Latihan Soal
1. Implementasikan algoritma 1-NN dalam program!
2. Implementasika algoritma k-NN dalam program!

---

## Slide 28

![Slide 28](images/03-nearest-neighbor-2026/slide-28.jpg)

Referensi
• Modul Ajar Machine Learning, Entin Martiana, Ali
Ridho Barakbah, Nur Rosyid Mubtadaí, Politeknik
Elektronika Negeri Surabaya, 2013.
• Machine Learning, Tom Mitchell, McGraw-Hill. 2008.

---

## Slide 29

![Slide 29](images/03-nearest-neighbor-2026/slide-29.jpg)
