# 5. Decision Tree

> Sumber: `5. Decission Tree.pdf` — 32 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/05a-decision-tree/slide-01.jpg)

Machine Learning
Decission Tree
Entin Martiana
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/05a-decision-tree/slide-02.jpg)

Konten
• Konsep Decission Tree
• Proses dalam Decission Tree
• Definisi Entropy
• Pembentukan Node

---

## Slide 3

![Slide 3](images/05a-decision-tree/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/05a-decision-tree/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami klasifikasi menggunakan Decission Tree
• Mampu menerapkan Decission Tree

---

## Slide 5

![Slide 5](images/05a-decision-tree/slide-05.jpg)

Konsep Decision Tree
Mengubah data menjadi pohon keputusan (decision tree) dan aturan-aturan
keputusan (rule)

Data

Decision
Tree

Rule

---

## Slide 6

![Slide 6](images/05a-decision-tree/slide-06.jpg)

Gambaran Pemakaian Decision Tree
Membuat aturan (rule) yang dapat digunakan untuk menentukan apakah seseorang
mempunyai potensi untuk menderita hipertensi atau tidak berdasarkan data usia, berat
badan dan jenis kelamin.

Nama

Usia

Berat

Berat

Kelamin

Ali

muda

overweight

pria

Edi

muda overweight

underweight

average pria

Annie

muda

average

Budiman Jenis Kelamin
tua
Herman

tua

Didi

wanita

muda

Rina

Ya

tua

Gatot

overweight

pria

overweight
underweight

Usia overweight

tua

average

muda

tua

Ya

Ya/Tidak

Tidak

Hipertensi
ya

underweight
tidak

wanita

tidak

pria

tidak

Tidak

ya
R1: IFpria
berat=average v berat=underweight
pria THEN hipertensi=tidak
tidak
R2: IF berat=overweight^kelamin=wanita
wanitaTHEN hipertensi=ya
ya
R3: IF berat=overweigt^kelamin=pria^
pria
tidak
usia=muda THEN hipertensi=ya
R4: IF berat=overweigt^kelamin=pria^
usia=tua THEN hipertensi=tidak

---

## Slide 7

![Slide 7](images/05a-decision-tree/slide-07.jpg)

Beberapa contoh pemakaian Decision Tree
• Diagnosa penyakit tertentu, seperti hipertensi, kanker, stroke dan
lain-lain
• Pemilihan produk seperti rumah, kendaraan, komputer dan lain-lain
• Pemilihan pegawai teladan sesuai dengan kriteria tertentu
• Deteksi gangguan pada komputer atau jaringan komputer seperti
Deteksi Entrusi, deteksi virus (trojan dan varians)
• Masih banyak lainnya.

---

## Slide 8

![Slide 8](images/05a-decision-tree/slide-08.jpg)

Konsep Data Dalam Decision Tree
• Data dinyatakan dalam bentuk tabel dengan atribut dan record.
• Atribut menyatakan suatu parameter yang dibuat sebagai kriteria dalam
pembentukan tree. Misalkan untuk menentukan main tenis, kriteria yang
diperhatikan adalah cuaca, angin dan temperatur. Salah satu atribut merupakan
atribut yang menyatakan data solusi per-item data yang disebut dengan target
atribut.
• Atribut memiliki nilai-nilai yang dinamakan dengan instance. Misalkan atribut
cuaca mempunyai instance berupa cerah, berawan dan hujan.

---

## Slide 9

![Slide 9](images/05a-decision-tree/slide-09.jpg)

Konsep Data Dalam Decision Tree
(Cont...)
Nama

Cuaca

Angin

Temperatur

Main

Ali

cerah

keras

panas

tidak

Budi

cerah

lambat

panas

ya

Heri

berawan

keras

sedang

tidak

Irma

hujan

keras

dingin

tidak

Diman

cerah

lambat

dingin

ya

Sample

attribut

Target atribut

---

## Slide 10

![Slide 10](images/05a-decision-tree/slide-10.jpg)

Proses Dalam Decision Tree
• Mengubah bentuk data (tabel) menjadi model tree.
• Mengubah model tree menjadi rule
• Menyederhanakan Rule (Pruning)

---

## Slide 11

![Slide 11](images/05a-decision-tree/slide-11.jpg)

Proses Data Menjadi Tree
Indentity
Atribut

Atribut 1

Atribut 2

Atribut 3

......

Atribut n

Target
Atribut

Atribut #1
Subset 1
Atribut #2

Subset 2
Atribut #2

Subset 3
Atribut #2

---

## Slide 12

![Slide 12](images/05a-decision-tree/slide-12.jpg)

Entropy
• S adalah ruang (data) sample yang digunakan untuk training.
• P+ adalah jumlah yang bersolusi positif (mendukung) pada data sample untuk kriteria
tertentu.
• P+ adalah jumlah yang bersolusi negatif (tidak mendukung) pada data sample untuk kriteria
tertentu.
• Besarnya Entropy pada ruang sample S didefinisikan dengan:

Entropy(S) = -p+ log2 p+ - p- log2 p-

---

## Slide 13

![Slide 13](images/05a-decision-tree/slide-13.jpg)

Definisi Entropy
• Entropy(S) adalah jumlah bit yang diperkirakan dibutuhkan untuk dapat
mengekstrak suatu kelas (+ atau -) dari sejumlah data acak pada ruang sample
S.
• Entropy bisa dikatakan sebagai kebutuhan bit untuk menyatakan suatu kelas.
Semakin kecil nilai Entropy maka semakin baik untuk digunakan dalam
mengekstraksi suatu kelas.
• Panjang kode untuk menyatakan informasi secara optimal adalah –log2 p bits
untuk messages yang mempunyai probabilitas p.
• Sehingga jumlah bit yang diperkiraank untuk mengekstraksi S ke dalam kelas
adalah:

-p+ log2 p+ - p- log2 p-

---

## Slide 14

![Slide 14](images/05a-decision-tree/slide-14.jpg)

Mengubah Tree Menjadi Rules
Atribut #1
Subset 1
Atribut #2

Subset 3

Subset 2
Atribut #2

Atribut #2

Subset 21

Subset 22

Answer 1

Answer 2

If atribut#1=subset2 ^ atribut#2=subset21
then answer=answer1
If atribut#1=subset2 ^ atribut#2=subset22
then answer=answer2

---

## Slide 15

![Slide 15](images/05a-decision-tree/slide-15.jpg)

Conjunction & Disjunction
Cuaca
Cerah

Angin
Lambat

Yes

Hujan
No

Berawan
No

Keras

No

Disjunction v
IF cuaca=hujan v cuaca=berawan THEN
MainTenis=No

Conjunction ^
IF cuaca=cerah ^ angin=lambat THEN
MainTenis=Yes
IF cuaca=cerah ^ angin=keras THEN
MainTenis=No

---

## Slide 16

![Slide 16](images/05a-decision-tree/slide-16.jpg)

Contoh Permasalahan Penentuan Seseorang Menderita
Hipertensi Menggunakan Decision Tree
Data diambil dengan 8 sample, dengan pemikiran bahwa yang memperngaruhi
seseorang menderita hipertensi atau tidak adalah usia, berat badan, dan jenis
kelamin.

Usia mempunyai instance:
muda dan tua
Berat badan mempunyai instance:
underweight, average dan overweight
Jenis kelamin mempunyai instance:
pria dan wanita

---

## Slide 17

![Slide 17](images/05a-decision-tree/slide-17.jpg)

Data Mentah

Decision Tree??

---

## Slide 18

![Slide 18](images/05a-decision-tree/slide-18.jpg)

Pembentukan Node
• Hitung Entropy

• Hitung Information Gain

• Atribut dengan Infromation Gain tertinggi dijadikan Node

---

## Slide 19

![Slide 19](images/05a-decision-tree/slide-19.jpg)

Entropy Awal
• Jumlah instance = 8
• Jumlah instance positif = 3
• Jumlah instance negatif = 5
EntropyHipertensi   Pinstan ce _ positif log 2 Pinstan ce _ positif  Pinstan ce _ negatif log 2 Pinstan ce _ negatif

 3 
 3   5 
 5 
 

log


log


  

2
2
 8 

 8   8 
 8 
 
 0.375  log 2 0.375   0.625  log 2 0.625 
 0.375  -1.415   0.625  - 0.678 
 0,531  0,424
 0,955

---

## Slide 20

![Slide 20](images/05a-decision-tree/slide-20.jpg)

Entropy Usia
• Jumlah instance = 8
• Instance Usia
• Muda

• Instance positif = 1
• Instance negatif = 3

• Tua

• Instance positif = 2
• Instance negatif = 2

• Entropy Usia
EntropyMuda   Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif
EntropyTua    Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif

• Entropy(muda) = 0.906
• Entropy(tua) = 1

---

## Slide 21

![Slide 21](images/05a-decision-tree/slide-21.jpg)

Gain Usia
GainS , Usia   EntropyS  



vMuda,Tua

Sv
S

EntropyS v 

S Muda
STua
 EntropyS  
EntropyS Muda  
EntropySTua 
S
S
4
4
 0.955   0.906   1
8
8
 0.955  0.453  0.5
 0.002

---

## Slide 22

![Slide 22](images/05a-decision-tree/slide-22.jpg)

Entropy Berat
• Jumlah instance = 8
• Intance Berat
• Overweight
• Instance positif = 3
• Instance negatif = 1

• Average
• Instance positif = 0
• Instance negatif = 2

• Underweight
• Instance positif = 0
• Instance negatif = 2

EntropyOverweight   Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif
Entropy Average   Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif

EntropyUnderweight    Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif
• Entropy(Overweight)=0.906
• Entropy(Average)=0.5
• Entropy(Underweight)=0.5

---

## Slide 23

![Slide 23](images/05a-decision-tree/slide-23.jpg)

Gain Berat
GainS , Berat   EntropyS  

Sv



vOverwight, Average,Underweigh
t

 EntropyS  
 0.955  

S Overweight
S

EntropyS Overweight 

4
0.906   2 0.5  2 0.5
8
8
8
 0.955  0.453  0.125  0.125
 0,252

S Average
S

S

EntropyS v 

EntropyS average 

SUnderweight
S

EntropySUnderweight 

---

## Slide 24

![Slide 24](images/05a-decision-tree/slide-24.jpg)

Entropy Jenis Kelamin
• Jumlah instance = 8
• Intance Jenis Kelamin
• Pria
• Instance positif = 2
• Instance negatif = 4

• Wanita
• Instance positif = 1
• Instance negatif = 1

EntropyPr ia    Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif

EntropyWanita    Pins tan ce _ positif log 2 Pins tan ce _ positif  Pins tan ce _ negatif log 2 Pins tan ce _ negatif

• Entropy(Pria)=1
• Entropy(Wanita)=0.75

---

## Slide 25

![Slide 25](images/05a-decision-tree/slide-25.jpg)

Gain Jenis Kelamin
GainS , JenisKela min   EntropyS  



vP ria,W anita

Sv
S

EntropyS v 

S P ria
SW anita
 EntropyS  
EntropyS P ria  
EntropySW anita
S
S
6
2
 0.955   1  0.75 
8
8
 0.955  0.75  0.188
 0,017

---

## Slide 26

![Slide 26](images/05a-decision-tree/slide-26.jpg)

• Atribut yang dipilih adalah atribut berat karena nilai Information Gainnya paling tinggi
Berat
Underweight

Overweight
Average

• Jumlah Instance untuk Overweight = 4
• Jumlah Instance untuk Average = 2
• Jumlah Instance untuk Underweight = 2
• Hitung Gain paling tinggi untuk dijadikan cabang berikutnya

---

## Slide 27

![Slide 27](images/05a-decision-tree/slide-27.jpg)

Node untuk cabang Overweight
• Jumlah instance = 4
• Instance (Berat = Overwight ) & Usia =
• Muda

• Instance positif = 1
• Instance negatif = 0

• Tua

• Instance positif = 2
• Instance negatif = 1

• Instance (Berat = Overwight ) & Jenis Kelamin =
• Pria

• Instance positif = 2
• Instance negatif = 1

• Wanita

• Instance positif = 1
• Instance negatif = 0

---

## Slide 28

![Slide 28](images/05a-decision-tree/slide-28.jpg)

Decision Tree yang dihasilkan

---

## Slide 29

![Slide 29](images/05a-decision-tree/slide-29.jpg)

Latihan Soal
WAKTU
PENDEK
PENDEK
PANJANG
PANJANG
PENDEK
PANJANG
PANJANG
PANJANG
PANJANG
PANJANG
PENDEK
PANJANG

PAKET
BESAR
KECIL
BESAR
KECIL
BESAR
KECIL
KECIL
KECIL
BESAR
KECIL
BESAR
BESAR

FREKWEKSI
SEDANG
RENDAH
SEDANG
TINGGI
TINGGI
RENDAH
TINGGI
SEDANG
TINGGI
SEDANG
SEDANG
RENDAH

PRIORITAS
RENDAH
TINGGI
TINGGI
RENDAH
TINGGI
TINGGI
RENDAH
RENDAH
TINGGI
RENDAH
TINGGI
TINGGI

GANGGUAN
GANGGUAN
GANGGUAN
NORMAL
NORMAL
GANGGUAN
GANGGUAN
GANGGUAN
NORMAL
NORMAL
GANGGUAN
NORMAL
NORMAL

1. Buatlah tree dan rule untuk mendeteksi adanya gangguan pada jaringan
komputer menggunakan data di atas
2. Berapa persen besarnya error yang terjadi jika data tersebut dimasukkan
pada rule yang didapatkan?

---

## Slide 30

![Slide 30](images/05a-decision-tree/slide-30.jpg)

Latihan Soal
USIA
TUA
TUA
MUDA
TUA
MUDA
MUDA
MUDA
TUA
MUDA
TUA
MUDA
TUA
MUDA
TUA
MUDA

KELAMIN
PRIA
PRIA
PRIA
PRIA
WANITA
PRIA
PRIA
WANITA
PRIA
PRIA
PRIA
PRIA
PRIA
PRIA
PRIA

MEROKOK
TIDAK
YA
YA
TIDAK
TIDAK
TIDAK
TIDAK
TIDAK
YA
YA
YA
YA
TIDAK
TIDAK
YA

OLAHRAGA
JANTUNG
YA
TIDAK
YA
TIDAK
TIDAK
TIDAK
TIDAK
TIDAK
TIDAK
YA
YA
YA
YA
TIDAK
TIDAK
YA
TIDAK
TIDAK
TIDAK
TIDAK
YA
YA
TIDAK
TIDAK
TIDAK
TIDAK
YA
TIDAK
TIDAK
TIDAK

1. Buatlah tree dan rule untuk mendeteksi penyakit jantung
menggunakan data di atas
2. Berapa persen besarnya error yang terjadi jika data
tersebut dimasukkan pada rule yang didapatkan?

---

## Slide 31

![Slide 31](images/05a-decision-tree/slide-31.jpg)

Referensi
• Decission Tree,
https://danangjunaedi.files.wordpress.com/2011/02/
decision-tree.ppt
• Decission Tree, Achmad Basuki, Iwan Syarif,
Politeknik Elektronika Negeri Surabaya, 2003.
• Machine Learning, Tom Mitchell, McGraw-Hill. 2008.

---

## Slide 32

![Slide 32](images/05a-decision-tree/slide-32.jpg)
