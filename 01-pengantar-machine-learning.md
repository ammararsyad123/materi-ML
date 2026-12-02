# 1. Pengantar Machine Learning

> Sumber: `1. Pengantar Machine Learning.pdf` — 34 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/01-pengantar-machine-learning/slide-01.jpg)

Machine Learning
Pengantar Machine Learning
Entin Martiana
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/01-pengantar-machine-learning/slide-02.jpg)

Konten
• Latar Belakang Machine Learning
• Definisi Machine Learning
• Penerapan Machine Learning
• Jenis Proses Learning
• Pokok Bahasan dalam Kuliah Machine Learning

---

## Slide 3

![Slide 3](images/01-pengantar-machine-learning/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/01-pengantar-machine-learning/slide-04.jpg)

Tujuan Instruksi Khusus
• Mengetahui definisi Mesin Pembelajaran
• Mengetahui jenis-jenis Pembelajaran
• Mengetahui data training dan data test dan
kegunaannya dalam mesin pembelajaran

---

## Slide 5

![Slide 5](images/01-pengantar-machine-learning/slide-05.jpg)

Learning from Data
The world is driven by data.
• Germany’s climate research centre generates 10 petabytes per year
• Google processes 24 petabytes per day
• The Large Hadron Collider produces 60 gigabytes per minute (~12 DVDs)
• There are over 50m credit card transactions a day in the US alone.

---

## Slide 6

![Slide 6](images/01-pengantar-machine-learning/slide-06.jpg)

The World of Data

6

Teknik Informatika - Politeknik Elektronika Negeri Surabaya

6

---

## Slide 7

![Slide 7](images/01-pengantar-machine-learning/slide-07.jpg)

7

---

## Slide 8

![Slide 8](images/01-pengantar-machine-learning/slide-08.jpg)

Learning from Data
Data is recorded from some real-world phenomenon.
What might we want to do with that data?

Prediction
- what can we predict about this phenomenon?
Description
- how can we describe/understand this phenomenon in a new way?

---

## Slide 9

![Slide 9](images/01-pengantar-machine-learning/slide-09.jpg)

Learning from Data
How can we extract knowledge from data to help humans take decisions?

How can we automate decisions from data?
How can we adapt systems dynamically to enable better user experiences?

Write code to explicitly
do the above tasks

Write code to make the computer
learn how to do the tasks

---

## Slide 10

![Slide 10](images/01-pengantar-machine-learning/slide-10.jpg)

Apa itu Machine Learning?
• Machine Learning adalah salah satu disiplin ilmu dari Computer Science
yang mempelajari bagaimana membuat komputer/mesin itu mempunyai
suatu kecerdasan
• Agar mempunyai suatu kecerdasan, komputer/mesin harus dapat belajar.
• Dengan kata lain, Machine Learning adalah suatu bidang keilmuan yang
berisi tentang pembelajaran komputer/mesin untuk menjadi cerdas

---

## Slide 11

![Slide 11](images/01-pengantar-machine-learning/slide-11.jpg)

Machine Learning
Where does it fit? What is it not?

Statistics / Mathematics

Artificial Intelligence
Data Mining

Computer Vision

Robotics

Machine Learning

---

## Slide 12

![Slide 12](images/01-pengantar-machine-learning/slide-12.jpg)

• Using machine learning to detect spam emails.
To: you@gmail.com
GET YOUR DIPLOMA TODAY!
If you are looking for a fast and cheap way to get a diploma,
this is the best way out for you. Choose the desired field and
degree and call us right now: For US: 1.845.709.8044 Outside
US: +1.845.709.8044 "Just leave your NAME & PHONE NO.
(with CountryCode)" in the voicemail. Our staff will get back to
you in next few days!

ALGORITHM
Naïve Bayes
Rule mining

---

## Slide 13

![Slide 13](images/01-pengantar-machine-learning/slide-13.jpg)

• Using machine learning to recommend books.

ALGORITHMS
Collaborative Filtering
Nearest Neighbour
Clustering

---

## Slide 14

![Slide 14](images/01-pengantar-machine-learning/slide-14.jpg)

• Using machine learning to identify faces and expressions.

ALGORITHMS
Decision Trees
Adaboost

---

## Slide 15

![Slide 15](images/01-pengantar-machine-learning/slide-15.jpg)

• Using machine learning to identify vocal patterns

ALGORITHMS
Feature Extraction
Probabilistic Classifiers
Support Vector Machines
+ many more….

---

## Slide 16

![Slide 16](images/01-pengantar-machine-learning/slide-16.jpg)

• ML for working with social network data: detecting fraud, predicting
click-thru patterns, targeted advertising, etc etc etc .

ALGORITHMS
Support Vector Machines
Collaborative filtering
Rule mining algorithms
Many many more….

---

## Slide 17

![Slide 17](images/01-pengantar-machine-learning/slide-17.jpg)

Driving a car
Recognising spam emails
Recommending books
Reading handwriting
Recognising speech, faces, etc

How would you write these programs?
Would you want to?!?!?!?

---

## Slide 18

![Slide 18](images/01-pengantar-machine-learning/slide-18.jpg)

Learning process
• Supervised learning
• Unsupervised learning
• Reinforcement learning

---

## Slide 19

![Slide 19](images/01-pengantar-machine-learning/slide-19.jpg)

Pembahasan di dalam ML
• Concept learning
• Bayesian learning
• Instance based learning (clustering)
• Neural Networks
• Genetic Algorithm
• Reinforcement Learning
• Dan lain-lain

---

## Slide 20

![Slide 20](images/01-pengantar-machine-learning/slide-20.jpg)

Concept learning
• Learning from examples
• General to specific ordering of hypotheses
• Uses only the positive data  Find-S
• Uses both positive and negative data  Candidate-Elimination
• Data harus konsisten
• Jawaban berada dalam 2 kemungkinan, ada atau tidak ada

---

## Slide 21

![Slide 21](images/01-pengantar-machine-learning/slide-21.jpg)

Contoh kasus
Data

Sky

AirTemp

Humidity

Wind

Water

Forecast

EnjoySport

1

Sunny

Warm

Normal

Strong

Warm

Same

Yes

2

Sunny

Warm

High

Strong

Warm

Same

Yes

3

Rainy

Cold

High

Strong

Warm

Change

No

4

Sunny

Warm

High

Strong

Cool

Change

Yes

---

## Slide 22

![Slide 22](images/01-pengantar-machine-learning/slide-22.jpg)

Bayesian Learning
• Learning from examples
• Termasuk ke dalam supervised learning
• Didasari pada Bayes Theorem
• Uses both positive and negative data
• Tidak mengharuskan data harus konsisten
• Jawaban ditunjukkan oleh nilai probabilitas
• Biasanya dipakai untuk fungsi-fungsi klasifikasi

---

## Slide 23

![Slide 23](images/01-pengantar-machine-learning/slide-23.jpg)

Instance based learning
(Clustering)
• Tidak melibatkan jawaban dalam data
• Termasuk ke dalam unsupervised learning
• Hanya membuat suatu klasifikasi tanpa label/jawaban
• Labelisasi (pemberian jawaban) menjadi tanggung jawab user

---

## Slide 24

![Slide 24](images/01-pengantar-machine-learning/slide-24.jpg)

Neural networks
• Mensimulasikan kerja otak manusia
• Neuron adalah satuan unit pemroses terkecil pada otak
• Bentuk standard ini mungkin dikemudian hari akan berubah
• Jaringan otak manusia tersusun tidak kurang dari 1013 buah neuron yang masingmasing terhubung oleh sekitar 1015 buah dendrite
• Fungsi dendrite adalah sebagai penyampai sinyal dari neuron tersebut ke neuron yang
terhubung dengannya
• Sebagai keluaran, setiap neuron memiliki axon, sedangkan bagian penerima sinyal
disebut synapse
• Penjelasan lebih rinci tentang hal ini dapat diperoleh pada disiplin ilmu biology
molecular
• Secara umum jaringan saraf terbentuk dari jutaan (bahkan lebih) struktur dasar neuron
yang terinterkoneksi dan terintegrasi antara satu dengan yang lain sehingga dapat
melaksanakan aktifitas secara teratur dan terus menerus sesuai dengan kebutuhan

---

## Slide 25

![Slide 25](images/01-pengantar-machine-learning/slide-25.jpg)

---

## Slide 26

![Slide 26](images/01-pengantar-machine-learning/slide-26.jpg)

Penimbang

penjumlahan

Keluaran

---

## Slide 27

![Slide 27](images/01-pengantar-machine-learning/slide-27.jpg)

Genetic Algorithm
Algoritma Genetika adalah algoritma yang memanfaatkan proses seleksi alamiah yang
dikenal dengan proses evolusi.
Dalam proses evolusi, individu secara terus-menerus mengalami perubahan gen untuk
menyesuaikan dengan lingkungan hidupnya. “Hanya individu-individu yang kuat yang
mampu bertahan”.
Proses seleksi alamiah ini melibatkan perubahan gen yang terjadi pada individu
melalui proses perkembang-biakan. Dalam algoritma genetika ini, proses perkembangbiakan ini menjadi proses dasar yang menjadi perhatian utama, dengan dasar berpikir:
“Bagaimana mendapatkan keturunan yang lebih baik”.

---

## Slide 28

![Slide 28](images/01-pengantar-machine-learning/slide-28.jpg)

Siklus Genetic Algorithm
Populasi
Awal

Evaluasi
Fitness

Seleksi
Individu
Reproduksi:
Cross-Over
Dan Mutasi

Populasi
Baru

---

## Slide 29

![Slide 29](images/01-pengantar-machine-learning/slide-29.jpg)

Reinforcement Learning

• Learning from experiences
• Memakai konsep reward dan punishment dalam proses learning

---

## Slide 30

![Slide 30](images/01-pengantar-machine-learning/slide-30.jpg)

a: action
i: input
r: reward
s: state

The standard reinforcement-learning model

---

## Slide 31

![Slide 31](images/01-pengantar-machine-learning/slide-31.jpg)

Components of
Reinforcement Learning
Reward: How good is this action?

Reward
Policy

Policy: what do I do now?

Value Function

Value function: how good is this state?

Model

Model: what happens if I do this action?

---

## Slide 32

![Slide 32](images/01-pengantar-machine-learning/slide-32.jpg)

Latihan Soal
1. Carilah artikel tentang Pengenalan Machine Learning!
2. Carilah aplikasi Machine Learning selain yang sudah dijelaskan
pada modul ini!
3. Carilah tema-tema dari PA PENS yang merupakan implementasi
dari Machine Learning!

---

## Slide 33

![Slide 33](images/01-pengantar-machine-learning/slide-33.jpg)

Referensi
• Modul Ajar Machine Learning, Entin Martiana, Ali
Ridho Barakbah, Nur Rosyid Mubtadaí, Politeknik
Elektronika Negeri Surabaya, 2013.
• Introduction to Machine Learning
http://www.cs.manchester.ac.uk/ugt/COMP24111
• Machine Learning, Tom Mitchell, McGraw-Hill. 2008.

---

## Slide 34

![Slide 34](images/01-pengantar-machine-learning/slide-34.jpg)
