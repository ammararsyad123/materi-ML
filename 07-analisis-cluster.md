# 7. Analisis Cluster

> Sumber: `7. Analisis Cluster_.pdf` — 23 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/07-analisis-cluster/slide-01.jpg)

Machine Learning
Cluster Analysis
Ali Ridho Barakbah
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/07-analisis-cluster/slide-02.jpg)

Konten
• Cluster Analysis
• Variance
• Good Cluster
• Variance Within Cluster
• Variance Between Cluster
• Centroid Proximity Cluster
• Error Ratio

---

## Slide 3

![Slide 3](images/07-analisis-cluster/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/07-analisis-cluster/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami bagaimana menilai sebuah hasil
klasterisasi yang baik
• Mampu menerapkan Klasterisasi dan Analisa Klaster

---

## Slide 5

![Slide 5](images/07-analisis-cluster/slide-05.jpg)

Cluster Analysis
• Variance
• Sum of Squared Error
• Centroid Proximity Index
• Error ratio

---

## Slide 6

![Slide 6](images/07-analisis-cluster/slide-06.jpg)

Variance
• Digunakan untuk mengukur nilai penyebaran dari
data-data hasil clustering
• Dipakai untuk data yang bertipe unsupervised
• Variance pada clustering ada 2 macam:
• Variance within cluster
• Variance between clusters

---

## Slide 7

![Slide 7](images/07-analisis-cluster/slide-07.jpg)

Good cluster
is when the members of a cluster have a
high degree of similarity to each other
(internal homogeneity) and are not like
members of other clusters (external
homogeneity)

---

## Slide 8

![Slide 8](images/07-analisis-cluster/slide-08.jpg)

Variance & homogeneity
Variance
internal homogeneity 
within cluster

(Vw)

Variance
(V )
external homogeneity 
between clusters
b

---

## Slide 9

![Slide 9](images/07-analisis-cluster/slide-09.jpg)

Ideal cluster
• The ideal cluster has minimum Vw to express internal
homogeneity and maximum Vb to express external
homogeneity.

minimum

V=

Vw
Vb

---

## Slide 10

![Slide 10](images/07-analisis-cluster/slide-10.jpg)

---

## Slide 11

![Slide 11](images/07-analisis-cluster/slide-11.jpg)

Cluster Variance
1


vc 
 di  di 

nc  1 i 1 

2

nc

__

vc2 = variance pada cluster c
c = 1..k, dimana k = jumlah cluster
nc = jumlah data pada cluster c
di = data ke-i pada suatu cluster
di = rata-rata dari data pada suatu cluster

2

---

## Slide 12

![Slide 12](images/07-analisis-cluster/slide-12.jpg)

Variance within cluster
1 k
2
ni  1  vi
vw 

N  k i 1
vw = variance within cluster
N = jumlah semua data

---

## Slide 13

![Slide 13](images/07-analisis-cluster/slide-13.jpg)

Variance between clusters
k



1
vb 
ni di  d

k  1 i 1

d = rata-rata dari di



2

---

## Slide 14

![Slide 14](images/07-analisis-cluster/slide-14.jpg)

Variance dari semua cluster

vw
v
vb

---

## Slide 15

![Slide 15](images/07-analisis-cluster/slide-15.jpg)

Sum of Squared Error
• The most widely used criterion to quantify cluster
homogeneity is the Sum of Squared Error (SSE)
criterion

---

## Slide 16

![Slide 16](images/07-analisis-cluster/slide-16.jpg)

Centriod Proximity Index
• Proposed by Barakbah and Kiyoki1
• To analyze the closeness of the final centroids of the clustering
result to the centroids of the real data sets.

where ci is i-th final centroid of clustering result and ri is i-th
real centroid of datasets.
1Ali Ridho Barakbah, Yasushi Kiyoki, "A Fast Algorithm for K-Means Optimization using Pillar

Algorithm", The 2nd International Workshop with Mentors on Databases, Web and Information
Management for Young Researchers, August 2-4, 2010, Tokyo, Japan.

---

## Slide 17

![Slide 17](images/07-analisis-cluster/slide-17.jpg)

Error ratio
• Dipakai jika dataset yang digunakan adalah supervised
• Biasanya digunakan untuk mengukur tingkat presisi dari metode
clustering
• Rumus:
missclassi fied
Error 
100 %
jumlahdata

---

## Slide 18

![Slide 18](images/07-analisis-cluster/slide-18.jpg)

Contoh sederhana
Data penyakit hipertensi

Data
ke-

Umur

Kegemukan

Hipertensi

1

muda

gemuk

Tidak

2

muda

sangat gemuk

Tidak

3

paruh baya

gemuk

Tidak

4

paruh baya

terlalu gemuk

Ya

5

tua

terlalu gemuk

Ya

Supervised data

label

---

## Slide 19

![Slide 19](images/07-analisis-cluster/slide-19.jpg)

Contoh Hasil Clustering
Kegemukan
terlalu
gemuk

sangat
gemuk

4

5
C2

2

Clustering tidak
mengenal label

gemuk
1

3
C1

Data penyakit
hipertensi

Umur
muda

paruh baya

tua

---

## Slide 20

![Slide 20](images/07-analisis-cluster/slide-20.jpg)

Menghitung error ratio
Label

Kombinasi 1
C1  Tidak
C2  Ya

Kombinasi 2
C1  Ya
C2  Tidak

Data 1

Tidak

Tidak

Ya

Data 2

Tidak

Ya

Tidak

Data 3

Tidak

Tidak

Ya

Data 4

Ya

Ya

Tidak

Data 5

Ya

Ya

Tidak

Misclassified

1

4

Error ratio

20%

80%

Semua
kemungkinan label
dicoba sehingga
ada n! kombinasi

Ambil error
ratio yang
terkecil

---

## Slide 21

![Slide 21](images/07-analisis-cluster/slide-21.jpg)

Latihan Soal
1. Tambahkan analisa klaster pada implementasi K-means untuk data
Ruspini dalam program!
2. Tambahkan analisa klaster pada implementasi Hirarki untuk data
Ruspini dalam program!

---

## Slide 22

![Slide 22](images/07-analisis-cluster/slide-22.jpg)

Referensi
• Tom Michael, Machine Learning, McGraw-Hill
publisher, 1997.
• Ali Ridho Barakbah, Machine Learning, Lecture
Handout, Electronic Engineering Polytechnic Institute
of Surabaya.
• UCI Repository, Ruspini Dataset.

---

## Slide 23

![Slide 23](images/07-analisis-cluster/slide-23.jpg)
