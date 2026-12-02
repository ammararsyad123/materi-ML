# 4. Validation Model (2026)

> Sumber: `4. Validation Model_2026.pdf` — 23 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/04-validation-model-2026/slide-01.jpg)

Machine Learning
Validation Model
Ali Ridho Barakbah
Tita Karlita
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/04-validation-model-2026/slide-02.jpg)

Konten
• Validation Model of Classification
• Holdout Method
• Random Subsampling
• K-fold Cross Validation
• Leave-one-out Cross Validation
• Bootstrap

---

## Slide 3

![Slide 3](images/04-validation-model-2026/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/04-validation-model-2026/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami bagaimana memecah the whole data
menjadi data training dan data test
• Mampu memecah the whole data menjadi data
training dan data test

---

## Slide 5

![Slide 5](images/04-validation-model-2026/slide-05.jpg)

Validation Model of Classification
•

Metode/cara mengevaluasi seberapa baik model klasifikasi akan bekerja pada data
baru yang belum pernah dilihat.

•

Ide dasarnya sama: pisahkan data jadi bagian latih (training) dan bagian uji (testing),
tapi caranya beda-beda.

1.
2.
3.
4.
5.

Holdout method
Random subsampling
K-fold cross validation
Leave-one-out cross validation
Bootstrap

---

## Slide 6

![Slide 6](images/04-validation-model-2026/slide-06.jpg)

1. Holdout Method
• Data dibagi satu kali saja, biasanya 70:30 atau 80:20. Sebagian jadi training, sisanya jadi testing.
• Model dilatih di data training, lalu diuji di data testing yang belum pernah dilihat model.
Kelebihan: cepat, mudah diimplementasikan.
Kekurangan:
• Hasilnya sangat bergantung pada bagaimana data dibagi.
• Kalau kebetulan pembagian tidak representatif (misal data testing kebetulan berisi kasus-kasus
mudah), estimasi performa bisa menyesatkan.
• Cocok untuk dataset besar di mana satu pembagian sudah cukup representatif.

---

## Slide 7

![Slide 7](images/04-validation-model-2026/slide-07.jpg)

1. Holdout Method
• Split dataset into two groups
• Training set: used to train the classifier
• Test set: used to estimate the error rate of the trained classifier

• The holdout method has two basic drawbacks
• In problems where we have a sparse dataset we may not be able to afford the “luxury” of
setting aside a portion of the dataset for testing
• Since it is a single train-and-test experiment, the holdout estimate of error rate will be
misleading if we happen to get an “unfortunate” split
Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 8

![Slide 8](images/04-validation-model-2026/slide-08.jpg)

2. Random Subsampling
•

Mirip holdout, tapi dilakukan berkali-kali dengan pembagian acak yang berbeda-beda
setiap kali.
• Setiap iterasi menghasilkan satu skor akurasi, lalu skor-skor itu dirata-ratakan.
Kelebihan: lebih stabil dibanding holdout tunggal karena tidak bergantung pada satu
pembagian saja.
Kekurangan: karena pembagian acak, ada kemungkinan sebuah data dipakai berkali-kali
sebagai testing sementara data lain tidak pernah terpilih — sedikit kurang sistematis
dibanding k-fold.

---

## Slide 9

![Slide 9](images/04-validation-model-2026/slide-09.jpg)

2. Random Subsampling
• Random subsampling performs K data splits of the entire dataset
• Each data split randomly selects a (fixed) number of examples without replacement
• For each data split we retrain the classifier from scratch with the training examples and then estimate Ei with the test
examples

• The true error estimate is obtained as the average of the separate estimates Ei
• This estimate is significantly better than the holdout estimate

Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 10

![Slide 10](images/04-validation-model-2026/slide-10.jpg)

3. K-fold Cross Validation
• Data dibagi jadi K bagian (fold) yang tidak tumpang tindih.
• Model dilatih K kali — setiap iterasi, satu fold jadi data uji dan
sisanya jadi data latih, bergiliran sampai semua fold pernah
jadi data uji tepat sekali.
• Skor akhirnya adalah rata-rata dari K hasil.
Saat klik "selanjutnya" beberapa kali — fold amber (data uji) bergeser setiap iterasi sampai kelima fold
pernah jadi data uji tepat sekali.
Kelebihan: setiap data pernah dipakai untuk testing maupun training, jadi hasilnya lebih stabil dan tidak
buang-buang data.
Kekurangan: butuh komputasi K kali lipat lebih banyak dibanding holdout biasa. Nilai K umum yang
dipakai: 5 atau 10.

---

## Slide 11

![Slide 11](images/04-validation-model-2026/slide-11.jpg)

3. K-fold Cross Validation
• Create a K-fold partition of the dataset
• For each of K experiments, use K - 1 folds for training and a different fold for testing
• This procedure is illustrated in the following figure for K = 4

• K-Fold cross validation is similar to random subsampling
• The advantage of KFCV is that all the examples in the dataset are eventually used for both training
and testing
• As before, the true error is estimated as the average error rate on test examples

Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 12

![Slide 12](images/04-validation-model-2026/slide-12.jpg)

4. Leave-one-out Cross Validation
• Kasus ekstrem dari k-fold, di mana K = jumlah total data (n).
• Jadi setiap iterasi hanya menyisihkan satu titik data saja sebagai data uji, dan sisanya (n-1) jadi
data latih.
• Diulang sebanyak n kali.
Kelebihan: memakai hampir seluruh data untuk training di setiap iterasi, sehingga estimasi bias-nya
sangat rendah — bagus untuk dataset kecil.
Kekurangan: sangat mahal secara komputasi untuk dataset besar (kalau punya 10.000 data, model
dilatih 10.000 kali!). Juga bisa punya varians tinggi karena tiap iterasi hanya beda satu data.

---

## Slide 13

![Slide 13](images/04-validation-model-2026/slide-13.jpg)

4. Leave-one-out Cross Validation
• LOO is the degenerate case of KFCV, where K is chosen as the total number of examples
• For a dataset with N examples, perform ?? Experiments
• For each experiment use N - 1 examples for training and the remaining example for testing

• As usual, the true error is estimated as the average error rate on test examples

Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 14

![Slide 14](images/04-validation-model-2026/slide-14.jpg)

How many folds are needed?
• With a large number of folds
+ The bias of the true error rate estimator will be small (the estimator will be very accurate)
– The variance of the true error rate estimator will be large
– The computational time will be very large as well (many experiments)

• With a small number of folds
+ The number of experiments and, therefore, computation time are reduced
+ The variance of the estimator will be small
– The bias of the estimator will be large (conservative or larger than the true error rate)

• In practice, the choice for K depends on the size of the dataset
– For large datasets, even 3-fold cross validation will be quite accurate
– For very sparse datasets, we may have to use leave-one-out in order to train on as many examples as possible

• A common choice for is K=10
Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 15

![Slide 15](images/04-validation-model-2026/slide-15.jpg)

5. Bootstrap
•

Berbeda dari yang lain, bootstrap membentuk data training dengan sampling secara
acak DENGAN pengembalian (with replacement) dari data asli, sebanyak ukuran data
asli (n).
• Karena ada pengembalian, beberapa data bisa terpilih berkali-kali, dan ada yang tidak
terpilih sama sekali.
• Data yang tidak pernah terpilih dalam sampel itu (disebut out-of-bag, biasanya sekitar
36.8% dari data) dipakai sebagai data uji.
• Proses ini diulang berkali-kali (misal 100-1000 kali) dan hasilnya dirata-ratakan.
Kelebihan: sangat cocok untuk dataset yang kecil, karena bisa menghasilkan banyak
variasi sampel training. Juga menjadi dasar teknik ensemble seperti Random Forest
(bagging).
Kekurangan: karena ada duplikasi data, estimasinya bisa sedikit bias (optimis) dibanding
cross-validation biasa.

---

## Slide 16

![Slide 16](images/04-validation-model-2026/slide-16.jpg)

5. Bootstrap
• The bootstrap is a resampling technique with replacement
• From a dataset with ?? Examples
• Randomly select (with replacement) ?? examples and use this set for training
• The remaining examples that were not selected for training are used for testing
• This value is likely to change from fold to fold

• Repeat this process for a specified number of folds (??)
• As before, the true error is estimated as the average error rate on test data

Ricardo Gutierrez-Osuna, Pattern Analysis, CSE@TAMU

---

## Slide 17

![Slide 17](images/04-validation-model-2026/slide-17.jpg)

Ringkasan Perbandingan
Metode

Cocok untuk

Biaya komputasi

Catatan

1. Holdout

Dataset besar

Rendah

Cepat tapi bisa tidak stabil

2. Random subsampling

Dataset sedang

Sedang

Lebih stabil dari holdout

3. K-fold CV

Kebanyakan kasus

Sedang-tinggi

Standar industri, K=5 atau 10

4. LOOCV

Dataset kecil

Sangat tinggi

Bias rendah, varians tinggi

5. Bootstrap

Dataset kecil, ensemble

Tinggi

Dasar dari Random Forest

Rekomendasi praktis:
• untuk kebanyakan proyek, k-fold cross validation (K=5 atau 10) adalah pilihan
default yang paling seimbang antara akurasi estimasi dan biaya komputasi.
• Baru pertimbangkan LOOCV atau bootstrap kalau dataset memang sangat kecil.

---

## Slide 18

![Slide 18](images/04-validation-model-2026/slide-18.jpg)

Performance Analysis of Classification
• Commonly used error rate/ratio
• Dataset  supervised
• Used to analyze precision of classification result from
a classification algorithm

---

## Slide 19

![Slide 19](images/04-validation-model-2026/slide-19.jpg)

Tugas Klasifikasi dengan k-NN
• Case : klasifikasi bunga Iris
• Source : UCI Repository
• Number of attributes : 4
• Number of instances : 150
• Number of classes : 3
• Iris Setosa (50 instances)
• Iris Versicolour (50 instances)
• Iris Virginica (50 instances)

---

## Slide 20

![Slide 20](images/04-validation-model-2026/slide-20.jpg)

Bunga iris
Iris Setosa

Iris Versicolor

Iris Virginica

---

## Slide 21

![Slide 21](images/04-validation-model-2026/slide-21.jpg)

Latihan Soal
• Lakukan performance analysis pada data Iris dengan menggunakan validation
model:
• Holdout method
• Random subsampling
• K-fold cross validation
• Leave-one-out cross validation
• Bootstrap

• Lakukan klasifikasi masing-masing data uji coba dan hitunglah error ratio-nya.
• Hitunglah error ratio rata-rata pada semua data uji coba (dalam persen).
• Lakukan percobaan dengan melibatkan beberapa metode klasifikasi:
• 1-NN
• 3-NN
• 5-NN

---

## Slide 22

![Slide 22](images/04-validation-model-2026/slide-22.jpg)

Referensi
• Tom Michael, Machine Learning, McGraw-Hill publisher, 1997.
• Ali Ridho Barakbah, Machine Learning, Lecture Handout,
Electronic Engineering Polytechnic Institute of Surabaya.
• Ricardo Gutierrez-Osuna, Pattern Analysis, Lecture Courses,
Department of Computer Science and Engineering - Texas
A&M University.
• Tan, Steinbach, Kumar, Introduction to Data Mining, Pearson
publisher, 2005.
• UCI Repository, Iris Dataset.

---

## Slide 23

![Slide 23](images/04-validation-model-2026/slide-23.jpg)
