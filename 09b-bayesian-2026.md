# 9. Bayesian (2026)

> Sumber: `9. Bayesian_2026.pdf` — 50 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/09b-bayesian-2026/slide-01.jpg)

MACHINE LEARNING

Naive Bayes &
Gaussian Naive Bayes
Teori, perhitungan manual, dan penerapan Bayesian
dengan Python

Tita Karlita| 2026

P(C | X)

---

## Slide 2

![Slide 2](images/09b-bayesian-2026/slide-02.jpg)

Tujuan Pembelajaran
Memahami konsep

Menghitung manual

Menjelaskan probabilitas bersyarat,
Teorema Bayes, dan asumsi naive

Menghitung prediksi Naive Bayes dan
Gaussian NB langkah demi langkah

Mengimplementasikan

Mengevaluasi

Membangun model dengan Python
dan scikit-learn

Membaca confusion matrix, accuracy,
precision, recall, F1

Workshop Naive Bayes

2

---

## Slide 3

![Slide 3](images/09b-bayesian-2026/slide-03.jpg)

Peta Materi & Persiapan
1

2

3

4

Fondasi Probabilitas

Naive Bayes

Gaussian NB

Penerapan Bayesian

Yang perlu disiapkan

Google Colab / Jupyter

pandas & numpy

scikit-learn

Kertas & kalkulator

Notebook untuk praktik

Mengolah data

Model Naive Bayes siap pakai

Latihan hitung manual

Workshop Naive Bayes

3

---

## Slide 4

![Slide 4](images/09b-bayesian-2026/slide-04.jpg)

Fondasi Probabilitas
Konsep dasar yang menjadi pondasi Teorema Bayes

4

---

## Slide 5

![Slide 5](images/09b-bayesian-2026/slide-05.jpg)

Konsep Dasar Probabilitas
Ruang sampel (S): semua hasil yang mungkin terjadi.

Contoh: lempar 1 dadu, A = muncul angka genap

Kejadian (A): himpunan bagian dari ruang sampel.
Probabilitas: ukuran seberapa mungkin kejadian
terjadi.

P(A) = n(A) / n(S)
•

0 ≤ P(A) ≤ 1

•

P(S) = 1

•

P(bukan A) = 1 − P(A)

Workshop Naive Bayes

1

2

3

4

5

6

P(A) = 3/6 = 0,5
5

---

## Slide 6

![Slide 6](images/09b-bayesian-2026/slide-06.jpg)

Probabilitas Gabungan & Marginal
Tabel kontingensi: 100 mahasiswa

A

A∩B

B

•

Gabungan P(A∩B): A dan B terjadi bersamaan

•

Marginal P(A): peluang A tanpa memedulikan B,
dijumlah dari semua kemungkinan B

Workshop Naive Bayes

Lulus

Tidak lulus

Total

Ikut workshop

40

10

50

Tidak ikut

20

30

50

Total

60

40

100

P(Ikut ∩ Lulus) = 40/100 = 0,40
P(Lulus) = 60/100 = 0,60 (marginal)
P(Ikut) = 50/100 = 0,50 (marginal)

6

---

## Slide 7

![Slide 7](images/09b-bayesian-2026/slide-07.jpg)

Probabilitas Bersyarat
Peluang A terjadi jika B sudah diketahui terjadi. Ruang sampel “menyempit” menjadi B.
S

P(A | B) = P(A ∩ B) / P(B)
Contoh dari tabel kontingensi

B

A∩B

B menjadi “dunia baru”

Berapa peluang mahasiswa lulus jika ia ikut workshop?
P(Lulus | Ikut) = P(Lulus ∩ Ikut) / P(Ikut) = 0,40 / 0,50 = 0,80
Bandingkan: P(Lulus | Tidak ikut) = 0,20 / 0,50 = 0,40. Informasi “ikut workshop” mengubah peluang
lulus.

Workshop Naive Bayes

7

---

## Slide 8

![Slide 8](images/09b-bayesian-2026/slide-08.jpg)

Kejadian Independen vs Dependen
Independen
Kejadian A tidak memengaruhi B

P(A | B) = P(A)
P(A ∩ B) = P(A)·P(B)
Contoh: Lempar koin dua kali: hasil pertama tidak
mengubah peluang lemparan kedua

Workshop Naive Bayes

Dependen
Kejadian A dipengaruhi B

P(A | B) ≠ P(A)
Contoh: Mendung dan hujan: jika mendung,
peluang hujan naik

8

---

## Slide 9

![Slide 9](images/09b-bayesian-2026/slide-09.jpg)

Penurunan Teorema Bayes
1

Definisi probabilitas bersyarat

P(A | B) = P(A ∩ B) / P(B)

2

Dibalik untuk B jika A

P(B | A) = P(A ∩ B) / P(A)

3

Ambil P(A ∩ B) dari langkah 2

P(A ∩ B) = P(B | A) · P(A)

4

Substitusi ke langkah 1

Workshop Naive Bayes

P(A | B) = P(B | A) · P(A) / P(B)

9

---

## Slide 10

![Slide 10](images/09b-bayesian-2026/slide-10.jpg)

Komponen Teorema Bayes

P(C | X) = P(X | C) · P(C) / P(X)
Posterior

Likelihood

Prior

Evidence

P(C | X)

P(X | C)

P(C)

P(X)

Peluang kelas C setelah
melihat data X. Inilah
yang ingin kita cari.

Seberapa mungkin data
X muncul jika kelasnya
C.

Peluang awal kelas C
sebelum melihat data.

Peluang data X secara
umum. Sama untuk
semua kelas.

Workshop Naive Bayes

10

---

## Slide 11

![Slide 11](images/09b-bayesian-2026/slide-11.jpg)

Contoh Klasik: Tes Medis
Penyakit langka diderita 1% populasi. Tes mendeteksi orang sakit dengan benar 99%, tetapi memberi positif palsu
5% pada orang sehat. Jika hasil tes positif, berapa peluang benar-benar sakit?

1%

Positif: 9,9

P(Sakit | Positif)

Negatif: 0,1

= 9,9 / (9,9 + 49,5)
= 9,9 / 59,4

Positif: 49,5

≈ 16,7%

Negatif: 940,5

Intuisi sering salah menebak 99%. Prior yang
kecil (1%) sangat berpengaruh.

Sakit: 10

1.000 orang
99%

Sehat: 990

Workshop Naive Bayes

11

---

## Slide 12

![Slide 12](images/09b-bayesian-2026/slide-12.jpg)

Latihan 1: Teorema Bayes
LATIHAN MANUAL

Sebuah filter email mengetahui:
• 30% email adalah spam
• Kata “gratis” muncul di 60% email spam
• Kata “gratis” muncul di 5% email bukan spam
Pertanyaan:
1. Hitung P(Spam | “gratis”)
2. Hitung P(Bukan spam | “gratis”)
3. Email ini sebaiknya diklasifikasikan sebagai apa?

Workshop Naive Bayes

Petunjuk
Prior: P(Spam) = 0,3
Likelihood: P(gratis | Spam) = 0,6
Evidence:
P(gratis) = 0,6·0,3 + 0,05·0,7

12

---

## Slide 13

![Slide 13](images/09b-bayesian-2026/slide-13.jpg)

Naive Bayes Classifier
Dari Teorema Bayes menuju model klasifikasi

13

---

## Slide 14

![Slide 14](images/09b-bayesian-2026/slide-14.jpg)

Bayes sebagai Classifier

Data baru X

Hitung posterior

Prediksi

x₁, x₂, …, xₙ
(fitur)

P(C | X) untuk
setiap kelas C

Kelas dengan
posterior terbesar

Contoh: apakah hari ini cocok bermain tenis?
X = (Cuaca = Cerah, Suhu = Dingin, Kelembapan = Tinggi, Angin = Kencang)
Bandingkan P(Ya | X) dan P(Tidak | X), lalu pilih yang lebih besar.

Workshop Naive Bayes

14

---

## Slide 15

![Slide 15](images/09b-bayesian-2026/slide-15.jpg)

Masalah: Banyak Fitur
Likelihood untuk banyak fitur sekaligus:

Kombinasi nilai (fitur biner)
10.000.000

P(x₁, x₂, …, xₙ | C)
•

Harus menghitung peluang setiap kombinasi
nilai fitur

•

Jumlah kombinasi tumbuh secara eksponensial

•

Data latih tidak akan cukup untuk mengisi
semua kombinasi

1.048.576

1.000.000
100.000
10.000

1.024

1.000
100
10

32
4

1
2

5

10
Jumlah fitur

20

Solusi: asumsikan fitur saling independen jika kelas diketahui
Workshop Naive Bayes

15

---

## Slide 16

![Slide 16](images/09b-bayesian-2026/slide-16.jpg)

Asumsi Independensi Bersyarat (“Naive”)
Dengan asumsi ini:
Kelas C

P(X | C) = P(x₁|C) · P(x₂|C) · … · P(xₙ|C)

P(C | X) ∝ P(C) · ∏ P(xᵢ | C)
x₁

x₂

x₃

xₙ

Tidak ada garis antar fitur: fitur tidak saling memengaruhi jika
kelas diketahui

Disebut “naive” karena di dunia nyata fitur sering saling
berhubungan. Meski asumsinya sederhana, model ini tetap
bekerja baik untuk banyak kasus.

Cukup hitung peluang setiap fitur secara terpisah

Workshop Naive Bayes

16

---

## Slide 17

![Slide 17](images/09b-bayesian-2026/slide-17.jpg)

Aturan Keputusan MAP
Maximum A Posteriori: pilih kelas dengan posterior
terbesar.

ĉ = argmax P(C) · ∏ P(xᵢ | C)
C

Posterior tiap kelas (ilustrasi)
0,8

Prediksi: Kelas B

0,7

0,61
0,6
0,5

Mengapa P(X) boleh diabaikan?
P(X) bernilai sama untuk semua kelas. Membagi semua
kandidat dengan angka yang sama tidak mengubah
urutan kelas mana yang terbesar.

0,4

0,27

0,3
0,2

0,12

0,1
0,0
Kelas A

Workshop Naive Bayes

Kelas B

Kelas C

17

---

## Slide 18

![Slide 18](images/09b-bayesian-2026/slide-18.jpg)

Langkah Algoritma Naive Bayes
1

2

3

4

5

Siapkan data
latih

Hitung prior

Hitung likelihood

Kalikan

Pilih kelas

Fitur + label kelas

P(C) = jumlah kelas C
/ total data

P(xᵢ | C) untuk setiap
fitur dan kelas

P(C) · ∏ P(xᵢ | C)
untuk data uji

Kelas dengan nilai
terbesar (MAP)

Tahap 1–3 = training (sekali) • Tahap 4–5 = prediksi (setiap data baru)
Workshop Naive Bayes

18

---

## Slide 19

![Slide 19](images/09b-bayesian-2026/slide-19.jpg)

Contoh Manual (1): Dataset Bermain Tenis
No

Cuaca

Suhu

Kelembapan

Angin

Main

1

Cerah

Panas

Tinggi

Lemah

Tidak

2

Cerah

Panas

Tinggi

Kencang

Tidak

P(Ya) = 9/14 = 0,643

3

Mendung

Panas

Tinggi

Lemah

Ya

P(Tidak) = 5/14 = 0,357

4

Hujan

Sedang

Tinggi

Lemah

Ya

5

Hujan

Dingin

Normal

Lemah

Ya

6

Hujan

Dingin

Normal

Kencang

Tidak

7

Mendung

Dingin

Normal

Kencang

Ya

8

Cerah

Sedang

Tinggi

Lemah

Tidak

9

Cerah

Dingin

Normal

Lemah

Ya

10

Hujan

Sedang

Normal

Lemah

Ya

11

Cerah

Sedang

Normal

Kencang

Ya

12

Mendung

Sedang

Tinggi

Kencang

Ya

13

Mendung

Panas

Normal

Lemah

Ya

14

Hujan

Sedang

Tinggi

Kencang

Tidak

Workshop Naive Bayes

Hitung prior

5

Ya

9

Tidak

19

---

## Slide 20

![Slide 20](images/09b-bayesian-2026/slide-20.jpg)

Contoh Manual (2): Tabel Likelihood
Data uji X = (Cerah, Dingin, Tinggi, Kencang)
Cuaca

Ya

Tidak

Suhu

Ya

Tidak

Cerah

2/9

3/5

Panas

2/9

2/5

Mendung

4/9

0/5

Sedang

4/9

2/5

Hujan

3/9

2/5

Dingin

3/9

1/5

Kelembapan

Ya

Tidak

Angin

Ya

Tidak

Tinggi

3/9

4/5

Lemah

6/9

2/5

Normal

6/9

1/5

Kencang

3/9

3/5

Cara membaca: P(Cerah | Ya) = 2/9, artinya dari 9 hari bermain, 2 hari cuacanya cerah. Sel oranye adalah nilai yang
dipakai untuk data uji.
Workshop Naive Bayes

20

---

## Slide 21

![Slide 21](images/09b-bayesian-2026/slide-21.jpg)

Contoh Manual (3): Hitung Posterior
Posterior setelah dinormalisasi

Kelas Ya
9/14 · 2/9 · 3/9 · 3/9 · 3/9

= 0,0053

Kelas Tidak
5/14 · 3/5 · 1/5 · 4/5 · 3/5

= 0,0206

100%
90%
80%
70%
60%
50%
40%
30%
20%
10%
0%

79,5%

20,5%

Ya

Tidak

Prediksi: TIDAK bermain tenis

Normalisasi: 0,0206 / (0,0053 + 0,0206) ≈ 0,795
Workshop Naive Bayes

21

---

## Slide 22

![Slide 22](images/09b-bayesian-2026/slide-22.jpg)

Masalah Probabilitas Nol & Laplace Smoothing
Dari data, P(Mendung | Tidak) = 0/5 = 0. Satu nilai nol membuat seluruh perkalian menjadi nol!
Sebelum

Sesudah (α = 1)

Cuaca

Tidak

Cuaca

Tidak

Cerah

3/5

Cerah

4/8

Mendung

0/5

Mendung

1/8

Hujan

2/5

Hujan

3/8

P(xᵢ | C) = (n꜀ + α) / (n + α·k)
n꜀ = jumlah nilai xᵢ di kelas C
n = jumlah data kelas C
k = jumlah kategori fitur
α = 1 (Laplace)

Contoh: Mendung | Tidak = (0 + 1) / (5 + 1·3) = 1/8. Smoothing diterapkan ke semua sel agar total peluang tetap 1.

Workshop Naive Bayes

22

---

## Slide 23

![Slide 23](images/09b-bayesian-2026/slide-23.jpg)

Log Probability: Mengatasi Underflow
Mengalikan ratusan peluang kecil menghasilkan angka sangat kecil, sehingga komputer membulatkannya menjadi
0 (underflow).

Perkalian biasa

Jumlah logaritma

0,01 × 0,01 × … (200 kata)
= 10⁻⁴⁰⁰

log(0,01) + log(0,01) + …
= 200 × (−4,6) = −921

→ terbaca 0,0 oleh komputer

→ angka aman dan tetap bisa dibandingkan

ĉ = argmax [ log P(C) + Σ log P(xᵢ | C) ]
Workshop Naive Bayes

23

---

## Slide 24

![Slide 24](images/09b-bayesian-2026/slide-24.jpg)

Varian Naive Bayes
Varian

Tipe fitur

Likelihood

Contoh penggunaan

scikit-learn

Gaussian

Numerik kontinu

Distribusi normal

Tinggi badan, sensor, Iris

GaussianNB

Multinomial

Hitungan (count)

Frekuensi kata

Klasifikasi teks, spam

MultinomialNB

Bernoulli

Biner (0/1)

Ada / tidak ada

Kata muncul atau tidak

BernoulliNB

Categorical

Kategori

Tabel frekuensi

Data Bermain Tenis

CategoricalNB

Prinsip Bayes-nya sama. Yang berbeda hanya cara menghitung P(xᵢ | C) sesuai tipe data.

Workshop Naive Bayes

24

---

## Slide 25

![Slide 25](images/09b-bayesian-2026/slide-25.jpg)

Latihan 2: Prediksi Data Uji Baru
LATIHAN MANUAL

Gunakan dataset Bermain Tenis (14 data).
Data uji: Cuaca = Mendung, Suhu = Panas, Kelembapan =
Normal, Angin = Lemah
1.
2.
3.
4.

Hitung P(Ya) · ∏ P(xᵢ | Ya)
Hitung P(Tidak) · ∏ P(xᵢ | Tidak)
Apa yang terjadi pada kelas Tidak? Mengapa?
Ulangi dengan Laplace smoothing (α = 1)

Workshop Naive Bayes

Diskusi
Kerjakan berpasangan selama 10
menit, lalu bandingkan hasil dengan
pasangan lain.

25

---

## Slide 26

![Slide 26](images/09b-bayesian-2026/slide-26.jpg)

Praktik 1: Naive Bayes dengan Python
Langkah praktik

PRAKTIK CODING
import pandas as pd
from sklearn.preprocessing import OrdinalEncoder
from sklearn.naive_bayes import CategoricalNB
df = pd.read_csv('tenis.csv')
X, y = df.drop(columns='Main'), df['Main']
enc = OrdinalEncoder()
X_enc = enc.fit_transform(X)
model = CategoricalNB(alpha=1)
model.fit(X_enc, y)

Buat tenis.csv dari tabel 14 data

•

Encode kategori menjadi angka

•

Latih CategoricalNB

•

Prediksi data uji

•

Bandingkan dengan hitungan
manual

# Laplace

uji = [['Cerah','Dingin','Tinggi','Kencang']]
print(model.predict(enc.transform(uji)))
print(model.predict_proba(enc.transform(uji)))

Workshop Naive Bayes

•

Output yang diharapkan
['Tidak']

26

---

## Slide 27

![Slide 27](images/09b-bayesian-2026/slide-27.jpg)

Gaussian Naive Bayes
Naive Bayes untuk fitur numerik kontinu

27

---

## Slide 28

![Slide 28](images/09b-bayesian-2026/slide-28.jpg)

Masalah Fitur Kontinu
Tinggi (cm)

Berat (kg)

Kelas

180,2

85,1

Pria

175,6

78,4

Pria

160,3

52,0

Wanita

165,8

58,7

Wanita

170,1

?

?

Nilai baru seperti 170,1 belum pernah muncul di data
latih

Workshop Naive Bayes

Tabel frekuensi tidak bisa dipakai
Hampir setiap nilai unik. P(tinggi = 170,1 | Pria) = 0/4

Solusi: gunakan distribusi
Anggap setiap fitur per kelas mengikuti distribusi normal
(Gaussian)

28

---

## Slide 29

![Slide 29](images/09b-bayesian-2026/slide-29.jpg)

Distribusi Normal (Gaussian)
Kurva lonceng

−4σ

−3σ

Workshop Naive Bayes

−2σ

−1σ

μ

+1σ

+2σ

+3σ

+4σ

68%

dalam μ ± 1σ

95%

dalam μ ± 2σ

99,7%

dalam μ ± 3σ

•

μ (mean): pusat kurva

•

σ² (varians): seberapa lebar
sebaran

•

σ (standar deviasi): √σ²

•

Kurva simetris terhadap μ

29

---

## Slide 30

![Slide 30](images/09b-bayesian-2026/slide-30.jpg)

Probability Density Function (PDF) Gaussian
P(xᵢ | C) = 1/√(2πσ²꜀) · exp( −(xᵢ − μ꜀)² / (2σ²꜀) )

xᵢ
nilai fitur data uji

μ꜀

rata-rata fitur di kelas C

σ²꜀

varians fitur di kelas C

exp
fungsi eksponen (e
pangkat)

Contoh: fitur tinggi kelas Wanita, μ = 161,25 dan σ² = 8,92. Untuk xᵢ = 170:
P(170 | Wanita) = 1/√(2π·8,92) · exp(−(170 − 161,25)² / (2·8,92)) ≈ 0,00183
Catatan: ini kepadatan (density), bukan peluang. Nilainya boleh > 1, tetapi tetap bisa dibandingkan antar kelas.

Workshop Naive Bayes

30

---

## Slide 31

![Slide 31](images/09b-bayesian-2026/slide-31.jpg)

Estimasi Parameter μ dan σ²
μ = (1/n) Σ xⱼ

σ² = 1/(n−1) Σ (xⱼ − μ)²

Dihitung terpisah untuk setiap fitur dan setiap kelas. Contoh fitur tinggi:
Pria

x

x−μ

(x − μ)²

1

180

1

1

2

175

−4

16

3

183

4

16

4

178

−1

1

Total

716

μ_Pria = 716 / 4 = 179
σ²_Pria = 34 / 3 = 11,33
σ_Pria = √11,33 ≈ 3,37

34

scikit-learn memakai pembagi n (bukan n−1). Untuk data besar, bedanya sangat kecil.

Workshop Naive Bayes

31

---

## Slide 32

![Slide 32](images/09b-bayesian-2026/slide-32.jpg)

Langkah Gaussian Naive Bayes
1

Prior: P(C) = n꜀ / n

2

Mean & varians: μ, σ² per fitur per kelas

3

PDF Gaussian: P(xᵢ | C) untuk data uji

Perbedaan dengan NB kategorikal
Training: simpan μ dan σ², bukan tabel
frekuensi
Prediksi: likelihood dari rumus PDF, bukan dari
hitungan
Probabilitas nol: tidak terjadi, karena PDF
selalu > 0

4

Kalikan: P(C) · ∏ P(xᵢ | C)

5

Pilih maksimum: Kelas dengan skor tertinggi

Workshop Naive Bayes

32

---

## Slide 33

![Slide 33](images/09b-bayesian-2026/slide-33.jpg)

Contoh Manual (1): Data Pria & Wanita
No

Tinggi (cm)

Berat (kg)

Kaki (cm)

Kelas

1

180

85

28

Pria

2

175

78

27

Pria

3

183

90

29

Pria

4

178

82

28

Pria

5

160

52

23

Wanita

6

165

58

24

Wanita

7

158

50

22

Wanita

8

162

55

23

Wanita

Data uji: tinggi 170, berat 65, kaki 25
Prior: P(Pria) = P(Wanita) = 4/8 = 0,5

Workshop Naive Bayes

Parameter tiap kelas
Fitur

μ Pria

σ² Pria

μ Wanita

σ² Wanita

Tinggi

179,00

11,33

161,25

8,92

Berat

83,75

25,58

53,75

12,25

Kaki

28,00

0,67

23,00

0,67

Perhatikan: data uji berada di antara kedua kelas.
Gaussian NB menentukan kelas mana yang lebih
“dekat” dengan mempertimbangkan sebaran (σ²),
bukan hanya selisih dari mean.

33

---

## Slide 34

![Slide 34](images/09b-bayesian-2026/slide-34.jpg)

Contoh Manual (2): Hitung Likelihood & Posterior
PDF fitur tinggi (cm); data uji = 170
Pria

Wanita

0,14
0,12

Likelihood

Pria

Wanita

P(tinggi=170)

3,32×10⁻³

1,83×10⁻³

P(berat=65)

8,18×10⁻⁵

6,51×10⁻⁴

P(kaki=25)

5,72×10⁻⁴

2,43×10⁻²

× prior 0,5

7,78×10⁻¹¹

1,44×10⁻⁸

0,10
0,08
0,06
0,04
0,02
0,00
150

155

160

165

170

175

180

185

190

Untuk tinggi 170, kurva Pria sedikit lebih tinggi. Namun berat dan
ukuran kaki jauh lebih mendukung Wanita

Workshop Naive Bayes

Prediksi: WANITA
Skor Wanita ≈ 186 kali lebih besar. Fitur ukuran kaki
paling menentukan karena varians-nya kecil.

34

---

## Slide 35

![Slide 35](images/09b-bayesian-2026/slide-35.jpg)

Asumsi & Keterbatasan Gaussian NB
Data harus mendekati normal

Sensitif terhadap outlier

Fitur yang sangat miring (skewed) membuat likelihood
kurang akurat. Bisa dibantu dengan transformasi log.

Outlier menggeser μ dan memperbesar σ², sehingga kurva
melebar dan kurang tajam.

Fitur dianggap independen

Parameter var_smoothing

Tinggi dan berat sebenarnya berkorelasi. Asumsi naive
tetap dipakai demi kesederhanaan.

Menambahkan nilai kecil ke varians agar perhitungan stabil
saat σ² hampir 0. Default: 1e−9.

Workshop Naive Bayes

35

---

## Slide 36

![Slide 36](images/09b-bayesian-2026/slide-36.jpg)

Latihan 3: Gaussian NB Manual
LATIHAN MANUAL

Nilai UTS

Jam belajar

Hasil

85

10

Lulus

78

8

Lulus

90

12

Lulus

55

3

Gagal

60

4

Gagal

50

2

Gagal

Workshop Naive Bayes

Data uji: Nilai UTS = 70, Jam belajar = 6
1.
2.
3.
4.
5.

Hitung prior setiap kelas
Hitung μ dan σ² tiap fitur per kelas
Hitung PDF Gaussian untuk data uji
Kalikan dan tentukan prediksi
Cek jawaban dengan GaussianNB di Python

36

---

## Slide 37

![Slide 37](images/09b-bayesian-2026/slide-37.jpg)

Praktik 2: GaussianNB pada Dataset Iris
Rata-rata panjang petal

PRAKTIK CODING
7

from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score
X, y = load_iris(return_X_y=True)
X_tr, X_te, y_tr, y_te = train_test_split(
X, y, test_size=0.3, random_state=42,
stratify=y)
model = GaussianNB().fit(X_tr, y_tr)
print(model.theta_) # mean per kelas
print(model.var_)
# varians per kelas
print(accuracy_score(y_te, model.predict(X_te)))

5,55

6
5

4,26

4
3
2

1,46

1
0
Setosa

Versicolor

Virginica

91%
akurasi pada 45 data uji

Workshop Naive Bayes

37

---

## Slide 38

![Slide 38](images/09b-bayesian-2026/slide-38.jpg)

Penerapan Bayesian
Dari data mentah ke model yang dievaluasi

38

---

## Slide 39

![Slide 39](images/09b-bayesian-2026/slide-39.jpg)

Alur Proyek Machine Learning

Kumpulkan data

Preprocessing

Split data

Training

Prediksi

Evaluasi

Preprocessing

Split data

Evaluasi

Bersihkan data, tangani nilai
kosong, encode kategori, ubah
teks menjadi angka

Pisahkan data latih (70–80%) dan
data uji (20–30%) agar evaluasi
jujur

Ukur performa di data uji yang
belum pernah dilihat model

Workshop Naive Bayes

39

---

## Slide 40

![Slide 40](images/09b-bayesian-2026/slide-40.jpg)

Metrik Evaluasi: Confusion Matrix
Prediksi

Aktual

Positif

Positif

Negatif

TP

FN

True Positive

False Negative

Accuracy

Seberapa sering model benar

Precision

FP

TN

False Positive

True Negative

TP / (TP + FP)

Dari yang diprediksi positif, berapa yang benar

Recall
Negatif

(TP + TN) / total

TP / (TP + FN)

Dari yang benar-benar positif, berapa yang tertangkap

F1-score

2·P·R / (P + R)

Rata-rata harmonik precision dan recall

Workshop Naive Bayes

40

---

## Slide 41

![Slide 41](images/09b-bayesian-2026/slide-41.jpg)

Membaca Hasil Evaluasi: Contoh Iris
Prediksi →
Setosa

Setosa

Versicolor

Virginica

15
0
0

Versicolor

0
14
3

Virginica

0
1
12

Kelas

Precision

Recall

F1

Setosa

1,00

1,00

1,00

Versicolor

0,82

0,93

0,87

Virginica

0,92

0,80

0,86

Interpretasi
•

Setosa terpisah sempurna

•

4 kesalahan terjadi antara Versicolor dan
Virginica, karena ukuran petal keduanya saling
tumpang tindih

•

Akurasi total: 41/45 = 91%

← Aktual
Workshop Naive Bayes

41

---

## Slide 42

![Slide 42](images/09b-bayesian-2026/slide-42.jpg)

Naive Bayes untuk Teks: Bag-of-Words
Kalimat
D1: “hadiah gratis hadiah”

hadiah

gratis

rapat

besok

pagi

D2: “rapat besok pagi”

D1

2

1

0

0

0

D3: “gratis rapat besok”

D2

0

0

1

1

1

D3

0

1

1

1

0

Multinomial NB
Likelihood dihitung dari frekuensi kata di setiap kelas:
P(kata | C) = (jumlah kata di C + α) / (total kata
di C + α·|V|)

Workshop Naive Bayes

TF-IDF
Memberi bobot lebih kecil untuk kata yang muncul di
hampir semua dokumen (misalnya “dan”, “yang”),
sehingga kata yang khas lebih berpengaruh.

42

---

## Slide 43

![Slide 43](images/09b-bayesian-2026/slide-43.jpg)

Studi Kasus: Filter Spam SMS
Selamat! Anda menang hadiah undian, klaim
sekarang
SPAM

Klaim pulsa gratis dan hadiah hari ini

Jangan lupa rapat besok pagi jam 8

Kirim tugas besok sebelum makan siang
Data latih: 6 SMS (contoh mini untuk ilustrasi)

Workshop Naive Bayes

Hasil model pada data uji baru

SPAM

HAM

HAM

SMS uji

P(spam)

Prediksi

“hadiah gratis besok”

0,75

SPAM

“tugas rapat besok”

0,06

HAM

Mengapa cocok?
•

Kata khas spam (hadiah, gratis, klaim) memberi
likelihood tinggi

•

Training sangat cepat, cocok untuk ribuan SMS

•

Mudah dijelaskan: lihat kata yang paling
berpengaruh

43

---

## Slide 44

![Slide 44](images/09b-bayesian-2026/slide-44.jpg)

Praktik 3: Proyek Mini Klasifikasi Spam
PROYEK KELOMPOK
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.pipeline import make_pipeline
from sklearn.metrics import classification_report
df = pd.read_csv('sms_spam_id.csv')
X_tr, X_te, y_tr, y_te = train_test_split(
df['teks'], df['label'], test_size=0.2)
model = make_pipeline(TfidfVectorizer(),
MultinomialNB(alpha=1))
model.fit(X_tr, y_tr)
print(classification_report(y_te,
model.predict(X_te)))

Workshop Naive Bayes

Tugas kelompok
1

Eksplorasi data: jumlah spam vs ham

2

Preprocessing: huruf kecil, hapus tanda
baca

3

Bandingkan CountVectorizer vs TF-IDF

4

Coba nilai alpha berbeda

5

Laporkan precision, recall, dan F1

6

Presentasi 5 menit per kelompok

44

---

## Slide 45

![Slide 45](images/09b-bayesian-2026/slide-45.jpg)

Bidang Penerapan Lain
Filter spam
Email dan SMS

Deteksi penipuan
Transaksi kartu kredit

Workshop Naive Bayes

Analisis sentimen
Ulasan produk, media sosial

Klasifikasi berita
Kategori topik otomatis

Diagnosis medis
Prediksi penyakit dari gejala

Rekomendasi
Prediksi minat pengguna

45

---

## Slide 46

![Slide 46](images/09b-bayesian-2026/slide-46.jpg)

Penutup
Rangkuman, perbandingan, dan langkah selanjutnya

46

---

## Slide 47

![Slide 47](images/09b-bayesian-2026/slide-47.jpg)

Kelebihan & Kekurangan Naive Bayes
Kelebihan

Kekurangan

•

Sederhana dan mudah dipahami

•

Asumsi independensi jarang benar

•

Training dan prediksi sangat cepat

•

Probabilitas output sering terlalu yakin

•

Butuh data latih relatif sedikit

•

•

Bekerja baik untuk data teks berdimensi
tinggi

Masalah probabilitas nol (perlu
smoothing)

•

•

Menghasilkan probabilitas, bukan hanya
label

Gaussian NB kurang baik untuk data tidak
normal

•

Tidak menangkap interaksi antar fitur

Workshop Naive Bayes

47

---

## Slide 48

![Slide 48](images/09b-bayesian-2026/slide-48.jpg)

Perbandingan dengan Algoritma Lain
Aspek

Naive Bayes

Decision Tree

KNN

Kecepatan training

Sangat cepat

Cepat

Tanpa training

Kecepatan prediksi

Sangat cepat

Cepat

Lambat (data besar)

Data latih sedikit

Baik

Rawan overfit

Kurang baik

Interaksi antar fitur

Tidak menangkap

Menangkap

Menangkap

Data teks

Sangat baik

Kurang

Kurang

Interpretasi

Probabilitas

Aturan if-then

Tetangga terdekat

Pilih Naive Bayes sebagai baseline cepat, terutama untuk teks dan data dengan banyak fitur.
Workshop Naive Bayes

48

---

## Slide 49

![Slide 49](images/09b-bayesian-2026/slide-49.jpg)

Rangkuman
Teorema Bayes

Smoothing & log

Asumsi naive

fitur independen jika kelas diketahui

posterior ∝ likelihood × prior

Naive Bayes

MAP: pilih skor terbesar

Gaussian NB

likelihood dari PDF normal (μ, σ²)

Workshop Naive Bayes

Penerapan

teks, medis, evaluasi dengan F1

49

---

## Slide 50

![Slide 50](images/09b-bayesian-2026/slide-50.jpg)

Tugas Lanjutan
•

Implementasikan Gaussian NB dari nol (tanpa scikit-learn)
dengan numpy

•

Terapkan Naive Bayes pada dataset pilihan kelompok

•

Tulis laporan singkat: data, metode, hasil evaluasi, analisis
kesalahan

Referensi

Tanya Jawab

Mitchell, T. Machine Learning. McGraw-Hill, 1997.
Han, Kamber & Pei. Data Mining: Concepts and Techniques, 3rd ed.
Dokumentasi scikit-learn: Naive Bayes (scikit-learn.org)

Terima kasih
