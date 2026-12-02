# 6. Clustering (K-Means & Hierarchical)

> Sumber: `6. Clustering_.pdf` — 43 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/06-clustering/slide-01.jpg)

Machine Learning
Clustering
Ali Ridho Barakbah
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/06-clustering/slide-02.jpg)

Konten
• What is cluster?
• Partitioning Clustering
• Hierarchical Clustering
• Overlaping Clustering
• Hybrid
• Metode K-means
• Metode Hirarki

---

## Slide 3

![Slide 3](images/06-clustering/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/06-clustering/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami unsupervised learning
• Memahami proses klasterisasi

---

## Slide 5

![Slide 5](images/06-clustering/slide-05.jpg)

What is cluster?
a collection of objects which are “similar”
between them and are “dissimilar” to the
objects belonging to other clusters

http://www.elet.polimi.it/upload/matteucc/Clustering/tutorial_html/index.html

---

## Slide 6

![Slide 6](images/06-clustering/slide-06.jpg)

What is clustering?
the process of organizing objects into groups
whose members are similar in some way

http://www.elet.polimi.it/upload/matteucc/Clustering/tutorial_html/index.html

---

## Slide 7

![Slide 7](images/06-clustering/slide-07.jpg)

Ilustrasi clustering
clustering

?

---

## Slide 8

![Slide 8](images/06-clustering/slide-08.jpg)

Ilustrasi clustering

Similaritas berdasarkan warna

---

## Slide 9

![Slide 9](images/06-clustering/slide-09.jpg)

Ilustrasi clustering

Similaritas berdasarkan bentuk

---

## Slide 10

![Slide 10](images/06-clustering/slide-10.jpg)

Ilustrasi clustering

Similaritas berdasarkan jarak

---

## Slide 11

![Slide 11](images/06-clustering/slide-11.jpg)

Clustering vs Classification
Classification

Clustering

Data

supervised

unsupervised

Label

Ya

Tidak

Error ratio

Variance

Analisa hasil

---

## Slide 12

![Slide 12](images/06-clustering/slide-12.jpg)

Classification (kasus sederhana)
Data penyakit hipertensi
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

Supervised data

label

---

## Slide 13

![Slide 13](images/06-clustering/slide-13.jpg)

Penyelesaian dengan Decision Tree
Gemuk?
gemuk

Tidak

sangat
gemuk

Tidak

terlalu
gemuk

Ya

---

## Slide 14

![Slide 14](images/06-clustering/slide-14.jpg)

Classification (kasus sederhana)
Kegemukan

ya

terlalu
gemuk
sangat
gemuk
gemuk

Data
penyakit
hipertensi

tidak

Umur
muda

paruh baya

tua

---

## Slide 15

![Slide 15](images/06-clustering/slide-15.jpg)

Clustering (kasus sederhana)
Data penyakit hipertensi
Umur

Kegemukan

muda

gemuk

muda

sangat gemuk

paruh baya

gemuk

paruh baya

terlalu gemuk

tua

terlalu gemuk

Unsupervised data

tidak ada
label

---

## Slide 16

![Slide 16](images/06-clustering/slide-16.jpg)

Clustering (kasus sederhana)
Kegemukan
terlalu
gemuk
sangat
gemuk

Dikelompokkan
dengan cara
(algoritma) tertentu
berdasarkan
similaritas tertentu

gemuk

Data
penyakit
hipertensi

Umur
muda

paruh baya

tua

---

## Slide 17

![Slide 17](images/06-clustering/slide-17.jpg)

Karakteristik clustering
• Partitioning clustering
• Hierarchical clustering
• Overlapping clustering
• Hybrid

---

## Slide 18

![Slide 18](images/06-clustering/slide-18.jpg)

Partitioning clustering
• Disebut juga exclusive clustering
• Setiap data harus termasuk ke cluster tertentu
• Memungkinkan bagi setiap data yang termasuk cluster
tertentu pada suatu tahapan proses, pada tahapan
berikutnya berpindah ke cluster yang lain
• Contoh: K-means, residual analysis

---

## Slide 19

![Slide 19](images/06-clustering/slide-19.jpg)

Hierarchical clustering
• Setiap data harus termasuk ke cluster tertentu
• Suatu data yang termasuk ke cluster tertentu pada
suatu tahapan proses, tidak dapat berpindah ke
cluster lain
• Contoh: Single Linkage, Centroid Linkage, Complete
Linkage, Average Centroid

---

## Slide 20

![Slide 20](images/06-clustering/slide-20.jpg)

Overlapping clustering
• Setiap data memungkinkan termasuk ke beberapa
cluster
• Data mempunyai nilai keanggotaan (membership)
pada beberapa cluster
• Contoh: Fuzzy C-means, Gaussian Mixture

---

## Slide 21

![Slide 21](images/06-clustering/slide-21.jpg)

Hybrid

Mengawinkan karakteristik dari
partitioning, overlapping dan
hierarchical

---

## Slide 22

![Slide 22](images/06-clustering/slide-22.jpg)

Algoritma-algoritma clustering
• K-means
• Single Linkage
• Centroid Linkage
• Complete Linkage
• Average Linkage
• dll

---

## Slide 23

![Slide 23](images/06-clustering/slide-23.jpg)

K-means
• Termasuk partitioning clustering yang memisahkan data
ke k daerah bagian yang terpisah
• K-means algorithm sangat terkenal karena kemudahan
dan kemampuannya untuk mengklaster data besar dan
data outlier dengan sangat cepat
• Setiap data harus termasuk ke cluster tertentu
• Memungkinkan bagi setiap data yang termasuk cluster
tertentu pada suatu tahapan proses, pada tahapan
berikutnya berpindah ke cluster yang lain

---

## Slide 24

![Slide 24](images/06-clustering/slide-24.jpg)

Algoritma K-means
1. Tentukan k sebagai jumlah cluster yang ingin
dibentuk
2. Bangkitkan k centroids (titik pusat cluster) awal
secara random
3. Hitung jarak setiap data ke masing-masing centroids
4. Setiap data memilih centroids yang terdekat
5. Tentukan posisi centroids baru dengan cara
menghitung nilai rata-rata dari data-data yang
memilih pada centroid yang sama
6. Kembali ke langkah 3 jika posisi centroids baru
dengan centroids lama tidak sama.

---

## Slide 25

![Slide 25](images/06-clustering/slide-25.jpg)

Algoritma K-means

---

## Slide 26

![Slide 26](images/06-clustering/slide-26.jpg)

K-means Algorithm

---

## Slide 27

![Slide 27](images/06-clustering/slide-27.jpg)

Karakteristik K-means
• K-means sangat cepat dalam proses clustering
• K-means sangat sensitif pada pembangkitan centroids
awal secara random
• Memungkinkan suatu cluster tidak mempunyai anggota
• Hasil clustering dengan K-means bersifat tidak unik
(selalu berubah-ubah) - terkadang baik, terkadang jelek.
• K-means sangat sulit untuk mencapai global optimum

---

## Slide 28

![Slide 28](images/06-clustering/slide-28.jpg)

Ilustasi kelemahan K-means

---

## Slide 29

![Slide 29](images/06-clustering/slide-29.jpg)

Kelemahan K-means

---

## Slide 30

![Slide 30](images/06-clustering/slide-30.jpg)

Hierarchical clustering
• Single Linkage
• Centroid Linkage
• Complete Linkage
• Average Linkage

---

## Slide 31

![Slide 31](images/06-clustering/slide-31.jpg)

Direction of hierarchy
• Divisive
• 1 cluster to k clusters
• Top to down division

• Agglomerative
• N clusters to k clusters
• Down to top merge

---

## Slide 32

![Slide 32](images/06-clustering/slide-32.jpg)

Algoritma Hierarchical clustering
1. Tentukan k sebagai jumlah cluster yang ingin
dibentuk
2. Setiap data dianggap sebagai cluster. Kalau
N=jumlah data dan n=jumlah cluster, berarti ada
n=N.
3. Hitung jarak antar cluster
4. Cari 2 cluster yang mempunyai jarak antar cluster
yang paling minimal dan gabungkan (berarti n=n-1)
5. Jika n>k, kembali ke langkah 3

---

## Slide 33

![Slide 33](images/06-clustering/slide-33.jpg)

Algoritma Hierarchical clustering
4

5

4

3

3

1

1

5

2

2

4

5

1

5

3

1

3

4

2

2

3

4

5

1

2

1

2

3

4

5

---

## Slide 34

![Slide 34](images/06-clustering/slide-34.jpg)

Similarity between clusters?
• Single Linkage
 Minimum distance between cluster
• Centroid Linkage
 Centroid distance between cluster
• Complete Linkage
 Maximum distance between cluster
• Average Linkage
 Average distance between cluster

---

## Slide 35

![Slide 35](images/06-clustering/slide-35.jpg)

Pengukuran jarak
10
9
8

6

7

5

6

cluster 2

4

Berapa jarak
cluster 1 ke
cluster 2

3

?

5
4
3
2

1

2

3

4

cluster 1

1
0

1

2

5

6

7

8

9

10

---

## Slide 36

![Slide 36](images/06-clustering/slide-36.jpg)

Single Linkage
10
9
8

6

7

5

6

cluster 2

Jarak cluster 1
ke cluster 2
=
Jarak data 3 ke
data 4

4

5
4
3

3

2

1

2

3

4

cluster 1

1
0

1

2

5

6

7

8

9

10

---

## Slide 37

![Slide 37](images/06-clustering/slide-37.jpg)

Centroid Linkage
10

centroid
cluster 2

9
8

6

7

4

4

centroid
cluster 1

3

3

2

1

2

3

4

cluster 1

1
0

Jarak cluster 1 ke
cluster 2
=
Jarak centroid
cluster 1 ke
centroid cluster 2

5

6
5

cluster 2

1

2

5

6

7

8

9

10

---

## Slide 38

![Slide 38](images/06-clustering/slide-38.jpg)

Complete Linkage
10
9
8

6

7

5

6

cluster 2

Jarak cluster 1
ke cluster 2
=
Jarak data 1 ke
data 6

4

5
4
3

3

2

1

2

3

4

cluster 1

1
0

1

2

5

6

7

8

9

10

---

## Slide 39

![Slide 39](images/06-clustering/slide-39.jpg)

Average Linkage
10
9
8

6

7

5

6

cluster 2

Jarak cluster 1
ke cluster 2
=
Jarak antar data
------------------------nxm

4

5
4
3
2

1

2

3

4

cluster 1

1
0

Dimana:
n=jumlah data pada cluster 1
m=jumlah data pada cluster 2

3

1

2

5

6

7

8

9

10

---

## Slide 40

![Slide 40](images/06-clustering/slide-40.jpg)

Hierarchical Clustering & Dataset
• Single Linkage
Metode ini sangat cocok untuk dipakai pada kasus shape independent clustering, karena
kemampuannya untuk membentuk pattern tertentu dari cluster. Untuk kasus condensed
clustering, metode ini tidak bagus.

• Centroid Linkage
Metode ini baik untuk kasus clustering dengan normal data set distribution. Akan tetapi,
metode ini tidak cocok untuk data yang mengandung outlier.
• Complete Linkage
Metode ini sangat ampuh untuk memperkecil variance within cluster karena melibatkan
centroid pada saat penggabungan antar cluster. Metode ini juga baik untuk data yang
mengandung outlier.
• Average Linkage
Metode ini relatif yang terbaik dari metode-metode hierarchical. Namun, ini harus dibayar
dengan waktu komputasi yang paling tinggi dibandingkan dengan metode-metode
hierarchical yang lain.

---

## Slide 41

![Slide 41](images/06-clustering/slide-41.jpg)

Latihan Soal
1. Implementasikan K-means untuk data Ruspini dalam program!
2. Implementasikan Hirarki untuk data Ruspini dalam program!

---

## Slide 42

![Slide 42](images/06-clustering/slide-42.jpg)

Referensi
• Tom Michael, Machine Learning, McGraw-Hill
publisher, 1997.
• Ali Ridho Barakbah, Machine Learning, Lecture
Handout, Electronic Engineering Polytechnic Institute
of Surabaya.
• UCI Repository, Ruspini Dataset.

---

## Slide 43

![Slide 43](images/06-clustering/slide-43.jpg)
