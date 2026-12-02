# 8. Neural Network

> Sumber: `8. Neural Network_.pdf` — 41 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/08-neural-network/slide-01.jpg)

Machine Learning
Neural Network
Ali Ridho Barakbah
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/08-neural-network/slide-02.jpg)

Konten
• Latar Belakang JST
• Struktur Jaringan Syaraf
• Sejarah
• JST yang sederhana
• Perceptron
• Single Perceptron Learning

---

## Slide 3

![Slide 3](images/08-neural-network/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/08-neural-network/slide-04.jpg)

Tujuan Instruksi Khusus
• Mengetahui definisi JST
• Memahami proses dalam JST
• Memahami penerapan JST dalam sebuah
permasalahan

---

## Slide 5

![Slide 5](images/08-neural-network/slide-05.jpg)

Latar Belakang
• Kemampuan manusia dalam memproses informasi,
mengenal wajah, tulisan, dsb.
• Kemampuan manusia dalam mengidentifikasi wajah dari
sudut pandang yang belum pernah dialami sebelumnya.
• Bahkan anak-anak dapat melakukan hal tsb.
• Kemampuan melakukan pengenalan meskipun tidak tahu
algoritma yang digunakan.
• Proses pengenalan melalui peninderaan berpusat pada
otak sehingga menarik untuk mengkaji struktur otak
manusia

---

## Slide 6

![Slide 6](images/08-neural-network/slide-06.jpg)

Latar belakang
• Dipercayai bahwa kekuatan
komputasi otak terletak pada
• hubungan antar sel-sel syaraf
• hierarchical organization
• firing characteristics
• banyaknya jumlah hubungan

---

## Slide 7

![Slide 7](images/08-neural-network/slide-07.jpg)

---

## Slide 8

![Slide 8](images/08-neural-network/slide-08.jpg)

Struktur Jaringan pada Otak
• Neuron adalah satuan unit pemroses terkecil pada otak
• Bentuk standard ini mungkin dikemudian hari akan berubah
• Jaringan otak manusia tersusun tidak kurang dari 1013 buah neuron yang
masing-masing terhubung oleh sekitar 1015 buah dendrite
• Fungsi dendrite adalah sebagai penyampai sinyal dari neuron tersebut ke
neuron yang terhubung dengannya
• Sebagai keluaran, setiap neuron memiliki axon, sedangkan bagian penerima
sinyal disebut synapse
• Sebuah neuron memiliki 1000-10.000 synapse
• Penjelasan lebih rinci tentang hal ini dapat diperoleh pada disiplin ilmu
biology molecular
• Secara umum jaringan saraf terbentuk dari jutaan (bahkan lebih) struktur
dasar neuron yang terinterkoneksi dan terintegrasi antara satu dengan yang
lain sehingga dapat melaksanakan aktifitas secara teratur dan terus menerus
sesuai dengan kebutuhan

---

## Slide 9

![Slide 9](images/08-neural-network/slide-09.jpg)

Synapse

---

## Slide 10

![Slide 10](images/08-neural-network/slide-10.jpg)

A Neuron

© 2000 John Wiley & Sons, Inc.

---

## Slide 11

![Slide 11](images/08-neural-network/slide-11.jpg)

Sejarah
• McCulloch & Pitts (1943) dikenal sebagai orang yang pertama kali
memodelkan Neural Network. Sampai sekarang ide-idenya masih
tetap digunakan, misalnya:
• bertemuanya beberapa unit input akan memberikan computational power
• Adanya threshold

• Hebb (1949) mengembangkan pertama kali learning rule (dengan
alasan bahwa jika 2 neurons aktif pada saat yang bersamaan maka
kekuatan antar mereka akan bertambah)

---

## Slide 12

![Slide 12](images/08-neural-network/slide-12.jpg)

Sejarah
• Antara tahun 1950-1960an beberapa peneliti
melangkah sukses pada pengamatan tentang
perceptron
• Mulai tahun 1969 merupakan tahun kematian pada
penelitian seputar Neural Networks hampir selama 15
tahun (Minsky & Papert)
• Baru pada pertengahan tahun 80-an (Parker & LeCun)
menyegarkan kembali ide-ide tentang Neural
Networks

---

## Slide 13

![Slide 13](images/08-neural-network/slide-13.jpg)

Konsep Dasar Pemodelan Neural Networks

---

## Slide 14

![Slide 14](images/08-neural-network/slide-14.jpg)

• Sejumlah sinyal masukan x dikalikan dengan masing-masing
penimbang yang bersesuaian W
• Kemudian dilakukan penjumlahan dari seluruh hasil perkalian
tersebut dan keluaran yang dihasilkan dilalukan kedalam
fungsi pengaktip untuk mendapatkan tingkatan derajad sinyal
keluarannya F(x.W)
• Walaupun masih jauh dari sempurna, namun kinerja dari
tiruan neuron ini identik dengan kinerja dari sel otak yang kita
kenal saat ini
• Misalkan ada n buah sinyal masukan dan n buah penimbang,
fungsi keluaran dari neuron adalah seperti persamaan
berikut:
F(x,W) = f(w1x1 + … +wmxm)

---

## Slide 15

![Slide 15](images/08-neural-network/slide-15.jpg)

Fungsi-fungsi aktivasi

• Stept(x)
=
1 if x >= t, else 0
• Sign(x)
=
+1 if x >= 0, else –1
• Sigmoid(x) = 1/(1+e-x)
• Identity Function

---

## Slide 16

![Slide 16](images/08-neural-network/slide-16.jpg)

The first Neural Networks
Fungsi AND
X1

1

Y

X2

1

Threshold=2

AND
X1
0
0
1

X2
0
1
0

Y
0
0
0

1

1

1

---

## Slide 17

![Slide 17](images/08-neural-network/slide-17.jpg)

The first Neural Networks
Fungsi OR
X1

2

Y

X2

2

Threshold=2

OR
X1
0
0
1

X2
0
1
0

Y
0
1
1

1

1

1

---

## Slide 18

![Slide 18](images/08-neural-network/slide-18.jpg)

The first Neural Networks
Fungsi AND-NOT
X1

2

Y

X2

-1

Threshold=2

AND-NOT
X1
X2
0
0
0
1
1
0
1

1

Y
0
0
1
0

---

## Slide 19

![Slide 19](images/08-neural-network/slide-19.jpg)

The first Neural Networks
Fungsi XOR
2

X1

Z1

XOR
2

-1

Y
-1

X2

2

Z2

2

Threshold=2

X1
0
0

X2
0
1

Y
0
1

1
1

0
1

1
0

Threshold=2

X1 XOR X2 = (X1 AND NOT X2) OR (X2 AND NOT X1)

---

## Slide 20

![Slide 20](images/08-neural-network/slide-20.jpg)

Perceptron
• Sinonim untuk
Single-Layer, FeedForward Network
• Dipelajari pertama
kali pada tahun
50-an

---

## Slide 21

![Slide 21](images/08-neural-network/slide-21.jpg)

What can perceptrons represent?
1,1
0,1

0,0
•
•

1,1
0,1

AND

1,0

0,0

XOR

1,0

Fungsi yang memisahkan daerah menjadi seperti diatas dikenal
dengan Linearly Separable
Hanya linearly Separable functions yang dapat direpresentasikan
oleh suatu perceptron

---

## Slide 22

![Slide 22](images/08-neural-network/slide-22.jpg)

What can perceptrons represent?

Linear Separability is also possible in more than 3 dimensions –
but it is harder to visualise

---

## Slide 23

![Slide 23](images/08-neural-network/slide-23.jpg)

Single Perceptron Learning

Err = Target – Output
If (Err <> 0) {

Wj = Wj + miu * Ij * Err
}

miu = learning rate (-1 – 1)

---

## Slide 24

![Slide 24](images/08-neural-network/slide-24.jpg)

Case study - AND
Fungsi AND dengan bias

Fungsi AND

1
X1

W1

Y

X1

W2

W2

Y

W3

Threshold=2

X2

W1

Threshold=0

X2

---

## Slide 25

![Slide 25](images/08-neural-network/slide-25.jpg)

Description of parameter
• Input sequence = { 0 0,

0 1,
1 0,
11}
• Target = {0, 0, 0, 1}
• Input = {1, x1, x2}
• W = { w1, w2, w3}

---

## Slide 26

![Slide 26](images/08-neural-network/slide-26.jpg)

Training a perceptron
1
W1 = -0.3

I2
I3

I1
1
1
1
1

I2
0
0
1
1

W2 = 0.5

t = 0.0

W3 = -0.4

Error!
Update W

I3
Summation
Output
0 (1*-0.3) + (0*0.5) + (0*-0.4) = -0.3
0
1 (1*-0.3) + (0*0.5) + (1*-0.4) = -0.7
0
0 (1*-0.3) + (1*0.5) + (0*-0.4) = 0.2
1
1

---

## Slide 27

![Slide 27](images/08-neural-network/slide-27.jpg)

Kapan menghentikan proses learning?
• Total iterasi pada epoch (satu input sequence)
• Kesesuaian vektor satuan
• Diketahui Y  W lama dan W  W baru
• Hitung nilai skalar dari Y dan W (sy, sw)
sy =  (Σ yi2) sw =  (Σ wi2)
• Cari vektor satuan Y dan W (Ŷ, Ŵ)
w1 , w2 , w3
Ŷ = y1 , y2 , y3
Ŵ
=
sy sy sy
sw sw sw
• Jika Ŷ x Ŵ =1 maka berhenti

---

## Slide 28

![Slide 28](images/08-neural-network/slide-28.jpg)

Contoh kasus 1:
Pengenalan buah apel dan pisang
Panjang

Lebar

Nama buah

panjang

sedang

Pisang

panjang

pendek

Pisang

pendek

pendek

Apel

---

## Slide 29

![Slide 29](images/08-neural-network/slide-29.jpg)

Soft Computation Research
Group, EEPIS-ITS

Keterangan
• Apel  0, Pisang  1
• pendek  0, sedang  1, panjang  2

---

## Slide 30

![Slide 30](images/08-neural-network/slide-30.jpg)

Soft Computation Research
Group, EEPIS-ITS

Kalau ada buah yang panjangnya
sedang, dan lebarnya sedang,
maka termasuk buah apakah itu

?

---

## Slide 31

![Slide 31](images/08-neural-network/slide-31.jpg)

Transformasi ke nilai numerik

Panjang

Lebar

Nama buah

2

1

1

2

0

1

0

0

0

---

## Slide 32

![Slide 32](images/08-neural-network/slide-32.jpg)

Soft Computation Research
Group, EEPIS-ITS

Simple network

x1

w1=1
t >= 1

x2

w2=1

---

## Slide 33

![Slide 33](images/08-neural-network/slide-33.jpg)

Soft Computation Research
Group, EEPIS-ITS

Latihan

• Buatlah suatu pemodelan Neural
Networks untuk melakukan pengenalan
buah diatas dengan memakai bias

---

## Slide 34

![Slide 34](images/08-neural-network/slide-34.jpg)

Contoh kasus 2:
Deteksi penyakit hipertensi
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

---

## Slide 35

![Slide 35](images/08-neural-network/slide-35.jpg)

Soft Computation Research
Group, EEPIS-ITS

Keterangan
• Tidak hipertensi  0, Hipertensi  1
• muda  0, paruh baya  1, tua  2
• gemuk  0, sangat gemuk  1, terlalu gemuk 
2

---

## Slide 36

![Slide 36](images/08-neural-network/slide-36.jpg)

Kalau ada seseorang yang
berumur tua yang sangat
gemuk, maka apakah ia
kemungkinan mempunyai
hipertensi atau tidak?

---

## Slide 37

![Slide 37](images/08-neural-network/slide-37.jpg)

Transformasi ke nilai numerik

Umur

Kegemukan

Hipertensi

0

0

0

0

1

0

1

0

0

1

2

1

2

2

1

---

## Slide 38

![Slide 38](images/08-neural-network/slide-38.jpg)

Soft Computation Research
Group, EEPIS-ITS

Simple network

x1

w1=1
t>2

x2

w2=1

---

## Slide 39

![Slide 39](images/08-neural-network/slide-39.jpg)

Latihan Soal
1. Buatlah konfigurasi Perceptron untuk operator XOR!
2. Implementasikan dalam program untuk Perceptron operator AND!

---

## Slide 40

![Slide 40](images/08-neural-network/slide-40.jpg)

Referensi
• Tom Michael, Machine Learning, McGraw-Hill
publisher, 1997.
• Ali Ridho Barakbah, Machine Learning, Lecture
Handout, Electronic Engineering Polytechnic Institute
of Surabaya.
• UCI Repository, Ruspini Dataset.

---

## Slide 41

![Slide 41](images/08-neural-network/slide-41.jpg)
