# 5. Decision Tree (2026)

> Sumber: `5. Decission Tree 2026.pdf` — 21 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/05b-decision-tree-2026/slide-01.jpg)

MATA KULIAH MACHINE LEARNING

Decision Tree
Algoritma klasifikasi & regresi berbasis pembagian data secara rekursif
Tita Karlita - PENS

Decision Tree — Machine Learning

1

---

## Slide 2

![Slide 2](images/05b-decision-tree-2026/slide-02.jpg)

ORIENTASI

Di mana posisi Decision Tree?
Memahami peta besar sebelum masuk ke detail teknis

Machine Learning

Klasifikasi

Supervised Learning

Decision Tree
Regresi
Ensemble (Random Forest, XGBoost)

Decision tree adalah model non-parametrik yang bisa dipakai untuk klasifikasi (kategori) maupun regresi (nilai numerik), dan menjadi
fondasi bagi model ensemble modern seperti Random Forest dan Gradient Boosting.

Decision Tree — Machine Learning

2

---

## Slide 3

![Slide 3](images/05b-decision-tree-2026/slide-03.jpg)

INTUISI

Analogi: cara dokter mendiagnosis pasien
1

Apakah pasien demam?
Ya → lanjut periksa gejala lain

2

Ini persis cara kerja Decision Tree

Apakah disertai batuk kering?
Ya → curiga infeksi saluran napas

Setiap 'pertanyaan' adalah node pengujian fitur. Setiap
jawaban membawa kita ke pertanyaan berikutnya yang
lebih spesifik, sampai akhirnya sampai pada satu

3

Berapa lama durasi gejala?
> 7 hari → rujuk pemeriksaan lanjutan

Decision Tree — Machine Learning

kesimpulan (leaf node) — mirip permainan 20
pertanyaan.

3

---

## Slide 4

![Slide 4](images/05b-decision-tree-2026/slide-04.jpg)

KONSEP DASAR

Apa itu Decision Tree?
Model supervised learning yang membuat prediksi dengan membagi data secara berulang (rekursif) berdasarkan nilai fitur, hingga
setiap kelompok data menjadi cukup homogen.

Non-parametrik

White-box model

Dua mode

Tidak berasumsi bentuk distribusi

Jalur keputusan bisa dibaca &

Classifier untuk kategori,

data tertentu — beda dengan
regresi linear.

dijelaskan ulang, kontras dengan
neural network.

Regressor untuk nilai numerik
kontinu.

Decision Tree — Machine Learning

Fondasi ensemble
Menjadi building block Random
Forest & Gradient Boosting.

4

---

## Slide 5

![Slide 5](images/05b-decision-tree-2026/slide-05.jpg)

STRUKTUR

Anatomi sebuah Decision Tree
Usia > 30? (root)

ya

tidak

Punya rumah? (internal)

Disetujui

Penghasilan tinggi?

Ditolak

Disetujui

Ditolak

leaf nodes (keputusan akhir)

Root node

Decision Tree — Machine Learning

Internal node

Leaf node

5

---

## Slide 6

![Slide 6](images/05b-decision-tree-2026/slide-06.jpg)

INTUISI VISUAL

Decision boundary: mengapa berbentuk kotak?
Setiap split hanya menguji satu fitur pada satu waktu (mis. Usia ≤
30). Karena itu, batas antar kelas yang dihasilkan selalu berbentuk
potongan tegak lurus sumbu (axis-aligned) — bukan garis diagonal.

Implikasi penting:
Pola data yang sebenarnya diagonal/melengkung akan membutuhkan
banyak split kecil untuk didekati — salah satu kelemahan struktural
decision tree dibanding model seperti SVM.

Decision Tree — Machine Learning

6

---

## Slide 7

![Slide 7](images/05b-decision-tree-2026/slide-07.jpg)

ALGORITMA

Bagaimana tree dibangun?
Top-down, greedy, recursive partitioning

1

Mulai dengan seluruh data berada di root

2

Untuk tiap fitur, hitung skor kualitas split (Gini / Entropy)

3

Pilih fitur & threshold dengan skor terbaik (paling mengurangi impurity)

4

Bagi data menjadi sub-kelompok sesuai split terpilih

5

Ulangi langkah 2–4 secara rekursif pada tiap sub-kelompok

6

Berhenti jika node murni, mencapai max_depth, atau sampel < min_samples_split

Decision Tree — Machine Learning

7

---

## Slide 8

![Slide 8](images/05b-decision-tree-2026/slide-08.jpg)

METRIK SPLIT

Mengukur kualitas split: Gini & Entropy
Gini Impurity (dipakai CART)

Entropy & Information Gain (ID3/C4.5)

Gini(D) = 1 − Σ pᵢ²

Entropy(D) = −Σ pᵢ log₂(pᵢ)

0 = node murni sempurna

IG = Entropy(parent) − Σ weighted Entropy(anak)

Decision Tree — Machine Learning

8

---

## Slide 9

![Slide 9](images/05b-decision-tree-2026/slide-09.jpg)

CONTOH PERHITUNGAN

Latihan manual: dataset "Main Tenis"
Outlook

Sunny

Sunny

Overcast

Rain

Rain

Rain

Overcast

Sunny

Main tenis

No

No

Yes

Yes

Yes

No

Yes

Yes

Total: 8 sampel → 5 Yes, 3 No

Entropy(parent) = −(5/8 log₂ 5/8 + 3/8 log₂ 3/8) ≈ 0.954

Split by Outlook → weighted entropy ≈ 0.689

Information Gain = 0.954 − 0.689 ≈ 0.266 bit

Gini(parent) = 1 − [(5/8)² + (3/8)²] ≈ 0.469

→

Gini Gain ≈ 0.136

→ Gain posi f berar split "Outlook" layak dipakai karena mengurangi impurity dibanding dak displit.
Decision Tree — Machine Learning

9

---

## Slide 10

![Slide 10](images/05b-decision-tree-2026/slide-10.jpg)

METRIK LANJUTAN

Gain Ratio & Variance Reduction
Gain Ratio (C4.5)

Variance Reduction (untuk Regresi)

Mengatasi bias Information Gain terhadap fitur berkategori banyak

Saat target berupa nilai numerik (bukan kelas), metrik split berganti

(mis. "ID pelanggan").

dari Gini/Entropy menjadi pengurangan variance/MSE.

SplitInfo(D) = −Σ (|Dₖ|/|D|) log₂(|Dₖ|/|D|)

MSE(D) = (1/n) Σ (yᵢ − ȳ )²

GainRatio = InformationGain / SplitInfo

Split dipilih yang paling mengurangi weighted MSE gabungan anakanaknya.

Fitur dengan Gain Ratio tertinggi yang dipilih sebagai split — bukan

Leaf regresi memprediksi rata-rata nilai sampel dalam node — bukan

sekadar Information Gain tertinggi.

kelas mayoritas.

Decision Tree — Machine Learning

10

---

## Slide 11

![Slide 11](images/05b-decision-tree-2026/slide-11.jpg)

VARIAN ALGORITMA

ID3, C4.5, C5.0, CART, CHAID
Algoritma

Metrik

Tipe split

Data numerik

Pruning

ID3

Information Gain

Multi-way

Tidak

Tidak

C4.5

Gain Ratio

Multi-way

Ya

Ya

C5.0

Gain Ratio

Multi-way

Ya

Ya (lebih cepat)

CART

Gini / Variance

Biner

Ya

Cost-complexity

CHAID

Chi-square

Multi-way

Terbatas

Statistik

CART adalah algoritma yang diimplementasikan di scikit-learn (DecisionTreeClassifier/Regressor) — inilah yang kita pakai di praktikum.

Decision Tree — Machine Learning

11

---

## Slide 12

![Slide 12](images/05b-decision-tree-2026/slide-12.jpg)

GENERALISASI

Overfitting & strategi pruning
Pre-pruning

Post-pruning

Membatasi pertumbuhan tree sejak awal training.

Biarkan tree tumbuh penuh dahulu, lalu pangkas cabang tak
signifikan.

•

max_depth

Cost Complexity Pruning (CCP):

•

min_samples_split

Rα(T) = R(T) + α × |T|

•

min_samples_leaf

•

max_leaf_nodes
R(T)=impurity total, |T|=jumlah leaf, α=penalti kompleksitas. Di scikitlearn: cost_complexity_pruning_path().

Decision Tree — Machine Learning

12

---

## Slide 13

![Slide 13](images/05b-decision-tree-2026/slide-13.jpg)

GENERALISASI

Bias-variance tradeoff secara konkret

Tree dangkal → high bias (underﬁ ng): terlalu sederhana
untuk menangkap pola.
Tree dalam tanpa pruning → high variance (overﬁ ng):
menghafal noise data latih.
Titik optimal berada di mana akurasi validasi maksimal — bukan
di mana akurasi training maksimal.

Decision Tree — Machine Learning

13

---

## Slide 14

![Slide 14](images/05b-decision-tree-2026/slide-14.jpg)

PRAKTIK PRUNING

Memilih alpha optimal lewat cross-validation
cost_complexity_pruning_path() menghasilkan kandidat nilai α.
Setiap α dievaluasi lewat cross-validation, dan dipilih α yang
memaksimalkan akurasi validasi — bukan akurasi training.

α = 0 → tree penuh (paling kompleks, rawan overﬁt)
α besar → tree makin dipangkas, hingga akhirnya jadi 1 leaf

Decision Tree — Machine Learning

14

---

## Slide 15

![Slide 15](images/05b-decision-tree-2026/slide-15.jpg)

EVALUASI

Mengevaluasi performa Decision Tree

Klasifikasi: accuracy, precision, recall, F1-score, ROC-AUC | Regresi: MSE, RMSE, MAE, R²

Decision Tree — Machine Learning

15

---

## Slide 16

![Slide 16](images/05b-decision-tree-2026/slide-16.jpg)

DARI TEORI KE PRAKTIK

Tree hasil training nyata (dataset Titanic)

Decision Tree — Machine Learning

16

---

## Slide 17

![Slide 17](images/05b-decision-tree-2026/slide-17.jpg)

BRIDGING CONCEPT

Dari satu tree menuju ensemble
Bagging → Random Forest

Boos ng → Gradient Boos ng / XGBoost

Banyak tree dilatih pada bootstrap sample berbeda secara paralel,

Tree dibangun berurutan, tiap tree baru fokus memperbaiki

hasil di-voting/rata-rata.

kesalahan tree sebelumnya.

Efek: mengurangi variance

Efek: mengurangi bias

dilatih paralel, digabung

dilatih berurutan, saling koreksi

Decision Tree — Machine Learning

17

---

## Slide 18

![Slide 18](images/05b-decision-tree-2026/slide-18.jpg)

EVALUASI KRITIS

Kelebihan & kekurangan
Kelebihan

Kekurangan

✓ Mudah diinterpretasi (white-box)

✕ Rentan overfitting jika tak dipangkas

✓ Tanpa perlu scaling/normalisasi

✕ Tidak stabil (high variance)

✓ Tangani data numerik & kategorikal

✕ Bias axis-aligned, sulit pola diagonal

✓ Robust terhadap outlier ringan

✕ Greedy: belum tentu optimal global

✓ Prediksi cepat: O(depth)

✕ Kalah akurasi vs ensemble

Decision Tree — Machine Learning

18

---

## Slide 19

![Slide 19](images/05b-decision-tree-2026/slide-19.jpg)

APLIKASI NYATA

Studi kasus penerapan per domain
Domain

Use case

Contoh fitur

Kesehatan

Diagnosis awal diabetes

glukosa, BMI, usia

Finansial

Credit scoring / persetujuan kredit

penghasilan, riwayat kredit

Marketing

Prediksi customer churn

lama berlangganan, komplain

Manufaktur

Deteksi produk cacat

sensor suhu, tekanan

HR

Prediksi karyawan resign

kepuasan kerja, lembur

Decision Tree — Machine Learning

19

---

## Slide 20

![Slide 20](images/05b-decision-tree-2026/slide-20.jpg)

CEK PEMAHAMAN

Mitos vs fakta
MIT O S

F AKT A

Tree lebih dalam = selalu lebih akurat

Salah — tree terlalu dalam menyebabkan overfitting, akurasi validasi
justru turun.

MIT O S

F AKT A

Gini dan Entropy hasilnya jauh berbeda

Praktiknya hasil split hampir selalu sama; bedanya di kecepatan
komputasi (Gini tanpa logaritma).

MIT O S

F AKT A

Decision tree butuh normalisasi data

Tidak perlu — split berbasis threshold per fitur independen, tidak
sensitif skala.

Decision Tree — Machine Learning

20

---

## Slide 21

![Slide 21](images/05b-decision-tree-2026/slide-21.jpg)

RINGKASAN

Decision Tree: dari konsep ke praktik
Membagi data secara rekursif menggunakan Gini/Entropy sebagai kriteria split
Rawan overﬁ ng → wajib dikontrol dengan pre-/post-pruning
Fondasi penting bagi Random Forest & Gradient Boosting
Dievaluasi dengan accuracy/precision/recall (klasifikasi) atau MSE/R² (regresi)

Referensi lanjutan
• Breiman et al. (1984) — Classification and Regression Trees
• Quinlan (1986, 1993) — ID3 & C4.5
• Dokumentasi scikit-learn: sklearn.tree
• r2d3.us — A Visual Introduction to Machine Learning
Decision Tree — Machine Learning

21
