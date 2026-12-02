# 2. Konsep Pembelajaran (2026)

> Sumber: `2. Konsep Pembelajaran_2026.pdf` — 55 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/02-konsep-pembelajaran-2026/slide-01.jpg)

Machine Learning
Concept Learning
Ali Ridho Barakbah
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/02-konsep-pembelajaran-2026/slide-02.jpg)

Konten
• Ide Mesin Pembelajaran
• Learning Proses
• Find-S
• Candidate Elimination

---

## Slide 3

![Slide 3](images/02-konsep-pembelajaran-2026/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/02-konsep-pembelajaran-2026/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami konsep machine learning dan metode ML
yang sederhana
• Mampu menerapkan Find-S, Candidate Elimination

---

## Slide 5

![Slide 5](images/02-konsep-pembelajaran-2026/slide-05.jpg)

Mesin Pembelajaran
Bagaimana mesin dapat mempelajari sebuah konsep hanya dari contoh?
Concept Learning:
• proses komputer mempelajari suatu konsep berdasarkan contoh-contoh
yang diberikan.
• proses mesin belajar suatu aturan atau konsep dari contoh-contoh data
yang diberikan, sehingga aturan tersebut dapat digunakan untuk
menentukan kelas dari data baru.

---

## Slide 6

![Slide 6](images/02-konsep-pembelajaran-2026/slide-06.jpg)

Mesin Pembelajaran
Misalnya kita ingin komputer belajar konsep: "Cuaca yang cocok untuk bermain tenis.“
Kita berikan beberapa contoh:
Cuaca

Suhu

Bermain?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

Hujan

Dingin

Tidak

Komputer kemudian melihat pola dari data tersebut.
Dari contoh di atas, komputer bisa memperoleh aturan: Jika cuaca Cerah → Bermain = Ya
Inilah yang disebut concept learning.

---

## Slide 7

![Slide 7](images/02-konsep-pembelajaran-2026/slide-07.jpg)

Sebenarnya apa yang dipelajari mesin?
Mesin mencoba menemukan aturan yang dapat membedakan:
Contoh positif → termasuk konsep
Contoh negatif → tidak termasuk konsep
Misalnya konsep yang ingin dipelajari adalah "Buah Manis":
Buah

Warna

Rasa

Buah Manis?

Mangga

Kuning

Manis

Ya

Pisang

Kuning

Manis

Ya

Lemon

Kuning

Asam

Tidak

Mesin mencoba mencari karakteristik yang membuat suatu data masuk
kategori Ya atau Tidak.

---

## Slide 8

![Slide 8](images/02-konsep-pembelajaran-2026/slide-08.jpg)

Ada beberapa istilah penting
Misalnya:
<Cerah, Hangat> → Ya
• Instance = satu contoh data
→ <Cerah, Hangat>
• Attribute/Feature = karakteristik data
→ Cuaca dan Suhu
• Label/Class = jawaban yang ingin diprediksi
→ Ya/Tidak
• Hypothesis = aturan yang diduga oleh mesin
→ Jika Cerah → Ya
• Hypothesis Space = kumpulan semua aturan yang mungkin.

Cuaca

Suhu

Bermain?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

Hujan

Dingin

Tidak

---

## Slide 9

![Slide 9](images/02-konsep-pembelajaran-2026/slide-09.jpg)

Apa itu Hypothesis?
• Ini biasanya bagian yang membuat kita mulai bingung.
• Hypothesis = tebakan aturan yang dibuat mesin.

Cuaca

Suhu

Bermain?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

Hujan

Dingin

Tidak

• Misalnya setelah melihat beberapa data, mesin memiliki tebakan:
H1: Jika cuaca cerah → bermain
H2: Jika suhu hangat → bermain
H3: Jika cerah DAN hangat → bermain
• Ketiga aturan tersebut adalah hypothesis.
• Mesin kemudian menggunakan data training untuk menentukan
hypothesis mana yang masih masuk akal.

---

## Slide 10

![Slide 10](images/02-konsep-pembelajaran-2026/slide-10.jpg)

Lalu apa yang dilakukan Concept Learning?
• Misalnya sudah belajar:
Cerah → Bermain
• Kemudian ada data baru:
Cuaca = Cerah
Suhu = Dingin

DATA CONTOH
↓
Mesin mencari pola
↓
Membuat aturan / hypothesis
↓
Menguji apakah aturan cocok dengan data
↓
Mendapatkan aturan terbaik
↓
Digunakan untuk data baru

• Mesin dapat memprediksi:
Bermain = Ya
• Jadi tujuan akhirnya bukan sekadar menghafal data training, tetapi mampu
menentukan kelas dari data yang belum pernah dilihat.

---

## Slide 11

![Slide 11](images/02-konsep-pembelajaran-2026/slide-11.jpg)

Ide Mesin Pembelajaran
Fakta harian dalam 6 hari dan keputusan untuk berolah-raga sebagai berikut:
#

Cuaca

Temperatur

Kecepatan Angin

Berolah-raga

1

Cerah

Normal

Pelan

Ya

2

Cerah

Normal

Pelan

Ya

3

Hujan

Tinggi

Pelan

Tidak

4

Cerah

Normal

Kencang

Ya

5

Hujan

Tinggi

Kencang

Tidak

6

Cerah

Normal

Pelan

Ya

(1) Ketika cuaca cerah, apakah akan berolah-raga?
(2) Ketika cuaca cerah dan temperatur normal, apakah akan berolah-raga?

Penyajian keputusan berdasarkan
fakta inilah yang mengilhami
konsep dari mesin pembelajaran

---

## Slide 12

![Slide 12](images/02-konsep-pembelajaran-2026/slide-12.jpg)

ey raining
DataKT

Target

Attribut

Day

Cuaca

Temperatur

Kecepatan Angin

Berolah-raga

D1

Cerah

Normal

Pelan

Ya

D2

Cerah

Normal

Pelan

Ya

D3

Hujan

Tinggi

Pelan

Tidak

D4

Cerah

Normal

Kencang

Ya

D5

Hujan

Tinggi

Kencang

Tidak

D6

Cerah

Normal

Pelan

Ya

• Attribut adalah kolom data, ada atribut dan target
• Instance adalah isi dari attribut sebagai contoh attribut cuaca
mempunyai instance “cerah” dan “hujan”, sering ditulis dengan
cuaca={cerah,hujan}
• Record/tuple adalah baris data

---

## Slide 13

![Slide 13](images/02-konsep-pembelajaran-2026/slide-13.jpg)

Ide Mesin Pembelajaran
Pada dasarnya semua algoritma
yang dikembangkan dalam mesin
pembelajaran adalah algoritma
yang menghasilkan hipotesa dari
suatu keputusan berdasarkan data
pembelajaran yang diberikan.

---

## Slide 14

![Slide 14](images/02-konsep-pembelajaran-2026/slide-14.jpg)

Fact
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

## Slide 15

![Slide 15](images/02-konsep-pembelajaran-2026/slide-15.jpg)

Problem description
<?, Cold, High, ?, ?, ?>

Data 3

No

<Sunny, Warm, ?, ?, ?, ?>
Data 1, 2, 4

Yes

Our human brain can answer these questions.
But how the machine can answer?

---

## Slide 16

![Slide 16](images/02-konsep-pembelajaran-2026/slide-16.jpg)

Contoh Keputusan
Dari Hipotesa

HIPOTESA
H(Sunny, ?,?,?,?,?) = Ya

Bila cuaca cerah,
apakah akan
berolahraga?

H(?,Cold, High,?,?,?) = Tidak

CEK

JAWAB : YA

---

## Slide 17

![Slide 17](images/02-konsep-pembelajaran-2026/slide-17.jpg)

Learning Process
<?, ?, ?, ?, ?, ?>=Yes or No

Data

learning

hypothesis
<Sunny, Warm, ?, ?, ?, ?>=Yes

<Sunny, Warm, Normal,
Strong, Cool, Same>

Yes

---

## Slide 18

![Slide 18](images/02-konsep-pembelajaran-2026/slide-18.jpg)

Algoritma Concept Learning
Kita membutuhkan cara untuk mencari hypothesis.
1.

Find-S
Mencari aturan berdasarkan contoh-contoh positif.

2.

Candidate elimination
Mencari aturan berdasarkan contoh-contoh positif dan negatif.

MACHINE LEARNING
│
SUPERVISED LEARNING
│
CONCEPT LEARNING
│
"Belajar aturan dari contoh"
│
┌─────────┴─────────┐
│
│
Find-S
Candidate Elimination
│
│
contoh positif
positif + negatif

---

## Slide 19

![Slide 19](images/02-konsep-pembelajaran-2026/slide-19.jpg)

Find-S
• Find-S adalah suatu metode paling sederhana yang dapat digunakan untuk mendapatkan suatu
hipotesa berdasarkan data.
• Find-S adalah algoritma dasar untuk concept learning pada supervised learning.Find-S mencari
kesamaan nilai attribut untuk memperoleh suatu hipotesa
• Kelemahan dari Find-S adalah data yang digunakan harus bersifat konsisten dan tidak bias ???
(Terlalu sulit untuk dapat memperoleh data semacam ini pada persoalan nyata)
• Find-S digunakan untuk mencari hipotesis paling spesifik yang konsisten dengan seluruh
contoh positif pada data training.

---

## Slide 20

![Slide 20](images/02-konsep-pembelajaran-2026/slide-20.jpg)

Find-S
Contoh data:

Cuaca

Suhu

Main Tenis?

Cerah

Hangat

Ya

Cerah

Panas

Ya

Hujan

Dingin

Tidak

Cara kerja Find-S secara sederhana:
1. Mulai dari hipotesis yang paling spesifik.
2. Periksa hanya data dengan label positif (Ya).
3. Jika atribut pada contoh positif berbeda, atribut tersebut digeneralisasi menjadi ?.
4. Contoh negatif diabaikan.
Dari contoh di atas:
• Positif 1 →
• Positif 2 →
• Karena suhu berbeda →

<Cerah, Hangat>
<Cerah, Panas>
<Cerah, ?>

Jadi hipotesis akhirnya:
<Cerah, ?>
Artinya: Main tenis = Ya jika cuacanya Cerah, sedangkan suhu boleh apa saja.

---

## Slide 21

![Slide 21](images/02-konsep-pembelajaran-2026/slide-21.jpg)

Find-S
Find-S penting untuk memahami konsep dasar ML seperti
hypothesis space, generalization, concept learning, tetapi jarang
digunakan langsung untuk masalah ML modern karena sangat
sederhana dan mengabaikan contoh negatif.

---

## Slide 22

![Slide 22](images/02-konsep-pembelajaran-2026/slide-22.jpg)

Find-S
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

S=<

,

,

,

,

,

 >

instance 1

<Sunny, Warm, Normal, Strong, Warm, Same>

<Sunny, Warm, Normal, Strong, Warm, Same>

instance 2

<Sunny, Warm, High, Strong, Warm, Same>

<Sunny, Warm,

?

, Strong, Warm, Same>

<Sunny, Warm, High, Strong, Cool, Change>

<Sunny, Warm,

?

, Strong,

instance 3

Hasil akhir S = <Sunny,Warm,?,Strong,?,?>

?

,

? >

---

## Slide 23

![Slide 23](images/02-konsep-pembelajaran-2026/slide-23.jpg)

Hasil akhir S = <Sunny,Warm,?,Strong,?,?>

Artinya, menurut Find-S, seseorang akan EnjoySport = Yes jika:
• Sky
= Sunny
• AirTemp = Warm
• Wind
= Strong
• Humidity = bebas
• Water
= bebas
• Forecast = bebas

---

## Slide 24

![Slide 24](images/02-konsep-pembelajaran-2026/slide-24.jpg)

• Advantage
• Very simple

• Disadvantage
• Ignores the negative data

---

## Slide 25

![Slide 25](images/02-konsep-pembelajaran-2026/slide-25.jpg)

---

## Slide 26

![Slide 26](images/02-konsep-pembelajaran-2026/slide-26.jpg)

Candidate Elimination
Candidate Elimination adalah algoritma Concept Learning yang mencari
aturan yang paling mungkin benar dengan menggunakan contoh positif dan
negatif.
Cara paling mudah memahaminya:
mesin punya banyak calon aturan, lalu setiap data baru digunakan untuk
membuang aturan yang salah.

---

## Slide 27

![Slide 27](images/02-konsep-pembelajaran-2026/slide-27.jpg)

Candidate Elimination
Misalnya kita ingin mesin belajar:
Kapan seseorang melakukan olahraga?
Data training:
Cuaca

Suhu

Olahraga?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

• Awalnya mesin belum tahu aturannya.
• Mungkin karena cuaca, mungkin karena suhu, atau kombinasi keduanya.

---

## Slide 28

![Slide 28](images/02-konsep-pembelajaran-2026/slide-28.jpg)

Dua batas: S dan G
Candidate Elimination menggunakan dua batas:
S (Specific) = aturan yang paling spesifik yang masih sesuai dengan data.
G (General) = aturan yang paling umum yang masih sesuai dengan data.
Awalnya:
S = <Ø, Ø>
G = <?, ?>
Artinya:
Ø = belum menerima kondisi apa pun
? = kondisi apa pun diterima
PALING UMUM
G
│
│ ← calon-calon aturan
│
S
PALING SPESIFIK

Cuaca

Suhu

Olahraga?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

Daerah antara S dan G disebut Version Space, yaitu kumpulan aturan yang masih mungkin benar.

---

## Slide 29

![Slide 29](images/02-konsep-pembelajaran-2026/slide-29.jpg)

Langkah 1 — Data positif
Data pertama:
<Cerah, Hangat> → YA

Cuaca

Suhu

Olahraga?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

Karena ini contoh positif, S harus menerima contoh tersebut.
Maka:
S = <Cerah, Hangat>
G = <?, ?>
Artinya S sementara mengatakan:
"Olahraga jika cuaca Cerah DAN suhu Hangat."
Tapi belum yakin apakah kedua syarat tersebut memang diperlukan.

---

## Slide 30

![Slide 30](images/02-konsep-pembelajaran-2026/slide-30.jpg)

Langkah 2 — Ada positif lagi
Data berikutnya:
<Cerah, Dingin> → YA
Bandingkan dengan sebelumnya:
<Cerah, Hangat> → YA
<Cerah, Dingin> → YA
Cuaca sama: Cerah
Suhu berbeda: Hangat vs Dingin
Berarti suhu sepertinya tidak menentukan.
S dibuat lebih umum:
S = <Cerah, ?>
Artinya:
"Kalau Cerah → Ya, suhu bebas.“
Ini disebut generalization.

Cuaca

Suhu

Olahraga?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

---

## Slide 31

![Slide 31](images/02-konsep-pembelajaran-2026/slide-31.jpg)

Langkah 3 — Data negatif
Sekarang diberikan:
<Hujan, Hangat> → TIDAK

Cuaca

Suhu

Olahraga?

Cerah

Hangat

Ya

Cerah

Dingin

Ya

Hujan

Hangat

Tidak

G awalnya:
<?, ?>
Artinya semua kondisi dianggap bisa positif.
Ini bermasalah karena <Hujan, Hangat> seharusnya
negatif.

Maka:

Maka G harus dibuat lebih spesifik agar menolak data
negatif tersebut, tetapi tetap menerima data positif.

Sekarang:
S = <Cerah, ?>
G = <Cerah, ?>
S dan G bertemu.

Dari data yang sudah diketahui:
Cerah, Hangat → Ya
Cerah, Dingin → Ya
Hujan, Hangat → Tidak
Terlihat bahwa Cerah membedakan positif dan negatif.

G = <Cerah, ?>

Artinya aturan yang ditemukan adalah:
Jika cuaca Cerah → Olahraga = Ya.

---

## Slide 32

![Slide 32](images/02-konsep-pembelajaran-2026/slide-32.jpg)

Aturan paling penting untuk diingat
Inti Candidate Elimination:
POSITIF → S dibuat lebih GENERAL
NEGATIF → G dibuat lebih SPECIFIC
GENERAL (G)
↓
Version Space
↑
SPECIFIC (S)
Data POSITIF → S bergerak ↑
Data NEGATIF → G bergerak ↓
Mengapa?
Karena kalau ada contoh positif yang belum diterima S, aturan S terlalu sempit → perlu diperluas.
Sebaliknya, kalau ada contoh negatif yang masih diterima G, aturan G terlalu luas → perlu dipersempit.

---

## Slide 33

![Slide 33](images/02-konsep-pembelajaran-2026/slide-33.jpg)

Find-S vs Candidate Elimination
Find-S

Candidate Elimination

Menggunakan contoh positif

Menggunakan positif dan negatif

Mencari satu hipotesis spesifik

Mempertahankan S dan G

Contoh negatif diabaikan

Contoh negatif digunakan

Tidak menunjukkan semua kemungkinan

Menunjukkan Version Space

• Candidate Elimination adalah proses mempersempit kumpulan calon aturan
menggunakan data positif dan negatif sampai diperoleh aturan yang
konsisten dengan data training.
• Nama "Candidate Elimination" berasal dari proses tersebut: setiap ada data
baru, candidate hypothesis yang tidak cocok dieliminasi.

---

## Slide 34

![Slide 34](images/02-konsep-pembelajaran-2026/slide-34.jpg)

Candidate-Elimination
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

⟨Sky, AirTemp, Humidity, Wind, Water, Forecast⟩
Ingat aturan utamanya:
• Positif → generalisasi S
• Negatif → spesialisasi G
Kondisi awal
Belum ada data yang dipelajari.

S0 =
G0 =

<, , , , , >

∅ = belum menerima apa pun.

<?, ?, ?, ?, ?, ?>

? = menerima nilai apa pun.

---

## Slide 35

![Slide 35](images/02-konsep-pembelajaran-2026/slide-35.jpg)

Candidate-Elimination
Data 1 — Positif

< Sunny, Warm, Normal, Strong, Warm, Same >  YES
Karena positif, kita ubah S supaya menerima data tersebut.
S1 = <Sunny, Warm, Normal, Strong, Warm, Same> =Yes
G tetap:
𝐺 =

? ? ? ? ? ?

Jadi:
S = <Sunny, Warm, Normal, Strong, Warm, Same>
G = <?, ?, ?, ?, ?, ?>

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

## Slide 36

![Slide 36](images/02-konsep-pembelajaran-2026/slide-36.jpg)

Candidate-Elimination
Data 2 — Positif

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

⟨Sunny, Warm, High, Strong, Warm, Same⟩ → Yes
S0=⟨∅,∅,∅,∅,∅,∅⟩
G0=⟨?,?,?,?,?,?⟩
Bandingkan dengan S:
Atribut

S sebelumnya

Data 2

Hasil

Sky

Sunny

Sunny

Sunny

AirTemp

Warm

Warm

Warm

Humidity

Normal

High

?

Wind

Strong

Strong

Strong

Water

Warm

Warm

Warm

Forecast

Same

Same

Same

-

Hanya Humidity yang berbeda.
Maka atribut digeneralisasi sbb:
S2 = ⟨Sunny, Warm, ?, Strong, Warm, Same⟩
G masih:
𝐺 =

? ? ? ? ? ?

Artinya sementara diketahui:
EnjoySport = Yes jika Sunny, Warm, Wind Strong, Water
Warm, Forecast Same, sedangkan humidity tidak penting.

---

## Slide 37

![Slide 37](images/02-konsep-pembelajaran-2026/slide-37.jpg)

Candidate-Elimination
Data 3 — Negatif

S2 = ⟨Sunny, Warm, ?, Strong, Warm, Same⟩
𝐺 = ? ? ? ? ? ?
Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

<Rainy, Cold, High, Strong, Warm, Change> → No

Yang harus diubah adalah G, karena G:
? ? ? ? ? ?
masih menerima data negatif tersebut.
G dibuat lebih spesifik, tetapi tetap harus menerima
semua data positif yang telah dilihat.

Perbedaannya:
Atribut

Bandingkan data negatif dengan S:
𝑆2 = ⟨𝑆𝑢𝑛𝑛𝑦, 𝑊𝑎𝑟𝑚, ? , 𝑆𝑡𝑟𝑜𝑛𝑔, 𝑊𝑎𝑟𝑚, 𝑆𝑎𝑚𝑒⟩
Data negatif:

⟨Rainy, Cold, High, Strong, Warm, Change⟩

S

Data negatif

Sky

Sunny

Rainy

AirTemp

Warm

Cold

Humidity

?

High

Wind

Strong

Strong

Water

Warm

Warm

Forecast

Same

Change

Bisa dipakai
membedakan?

---

## Slide 38

![Slide 38](images/02-konsep-pembelajaran-2026/slide-38.jpg)

Candidate-Elimination
Data 3 — Negatif (lanjutan)

S2 = ⟨Sunny, Warm, ?, Strong, Warm, Same⟩
𝐺 = ? ? ? ? ? ?
Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

<Rainy, Cold, High, Strong, Warm, Change> → No
Ada 3 cara minimal untuk menolak data negatif:
Kandidat G pertama
Syaratkan Sky = Sunny:
⟨Sunny,?,?,?,?,?⟩
Kandidat G kedua
Syaratkan AirTemp = Warm:
⟨?,Warm,?,?,?,?⟩
Kandidat G ketiga
Syaratkan Forecast = Same:
⟨?,?,?,?,?,Same⟩
Sehingga:

Sedangkan S tetap:
S3=⟨Sunny,Warm,?,Strong,Warm,Same⟩
Ini bagian penting Candidate Elimination: G bisa terdiri dari lebih dari satu hypothesis.

Perbedaannya:
Atribut

S

Data negatif

Sky

Sunny

Rainy

AirTemp

Warm

Cold

Humidity

?

High

Wind

Strong

Strong

Water

Warm

Warm

Forecast

Same

Change

Bisa dipakai
membedakan?

---

## Slide 39

![Slide 39](images/02-konsep-pembelajaran-2026/slide-39.jpg)

S3=⟨Sunny,Warm,?,Strong,Warm,Same⟩
𝐺 = ? ? ? ? ? ?

Candidate-Elimination
Data 4 — Positif
Data terakhir:

⟨Sunny, Warm, High, Strong, Cool, Change⟩ → Yes
Karena positif, kita lihat S terlebih dahulu.
S sekarang:
⟨Sunny, Warm, ?, Strong, Warm, Same⟩
Bandingkan:
Atribut

S

Data 4

Hasil

Sky

Sunny

Sunny

Sunny

AirTemp

Warm

Warm

Warm

Humidity

?

High

?

Wind

Strong

Strong

Strong

Water

Warm

Cool

?

Forecast

Same

Change

?

Water dan Forecast berbeda.
Maka keduanya digeneralisasi: S4=⟨Sunny, Warm, ?, Strong, ?, ?⟩

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

## Slide 40

![Slide 40](images/02-konsep-pembelajaran-2026/slide-40.jpg)

Sekarang periksa G
Sebelumnya:

S4 = ⟨Sunny, Warm, ?, Strong, ?, ?⟩
𝐺 = ? ? ? ? ? ?

Karena Data 4 adalah positif, setiap G harus dapat menerima data tersebut.
 G1
⟨Sunny,?,?,?,?,?⟩
Data 4 memiliki Sky = Sunny.
Tetap.

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

 G2
⟨?,Warm,?,?,?,?⟩
Data 4 memiliki AirTemp = Warm.
Tetap.
 G3
⟨?,?,?,?,?,Same⟩
Tetapi Data 4:
𝐹𝑜𝑟𝑒𝑐𝑎𝑠𝑡 = 𝐶ℎ𝑎𝑛𝑔𝑒
G3 meminta:
𝐹𝑜𝑟𝑒𝑐𝑎𝑠𝑡 = 𝑆𝑎𝑚𝑒
Tidak menerima positive example.
Maka G3 dieliminasi.

Candidate-Elimination
Data 4 — Positif (lanjutan)

---

## Slide 41

![Slide 41](images/02-konsep-pembelajaran-2026/slide-41.jpg)

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

Hasil Akhir
Specific Boundary
S=⟨Sunny,Warm,?,Strong,?,?⟩
General Boundary
G={⟨Sunny,?,?,?,?,?⟩,⟨?,Warm,?,?,?,?⟩}
Jadi secara sederhana, dari data tersebut mesin sudah yakin bahwa:
 Sky
= Sunny
 AirTemp
= Warm
 Wind
= Strong
merupakan kondisi yang masih terdapat pada batas paling spesifik.

Tetapi dari batas G, mesin belum bisa menentukan apakah Sunny atau Warm yang benar-benar
wajib. Kedua kemungkinan tersebut masih konsisten dengan seluruh training data.

---

## Slide 42

![Slide 42](images/02-konsep-pembelajaran-2026/slide-42.jpg)

Ringkasan seluruh proses
S

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

Data
Awal

Class
—

<∅,∅,∅,∅,∅,∅>

G
<?,?,?,?,?,?>

1

Yes

<Sunny,Warm,Normal,Strong,Warm,Same>

<?,?,?,?,?,?>

2

Yes

<Sunny,Warm,?,Strong,Warm,Same>

<?,?,?,?,?,?>

3

No

<Sunny,Warm,?,Strong,Warm,Same>

4

Yes

<Sunny,Warm,?,Strong,?,?>

<Sunny,?,?,?,?,?>,
<?,Warm,?,?,?,?>,
<?,?,?,?,?,Same>
<Sunny,?,?,?,?,?>,
<?,Warm,?,?,?,?>

Yang perlu ditekankan: S dan G tidak harus bertemu.
Pada contoh ini mereka belum bertemu, sehingga masih terdapat beberapa hypothesis dalam
Version Space.

---

## Slide 43

![Slide 43](images/02-konsep-pembelajaran-2026/slide-43.jpg)

---

## Slide 44

![Slide 44](images/02-konsep-pembelajaran-2026/slide-44.jpg)

---

## Slide 45

![Slide 45](images/02-konsep-pembelajaran-2026/slide-45.jpg)

Candidate-Elimination
Data 1 — Positif

S0

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

S1

<, , , , , >

< Sunny, Warm, Normal, Strong, Warm, Same >  YES

Karena positif, kita ubah S supaya menerima data tersebut.
S1: <Sunny, Warm, Normal, Strong, Warm, Same> =Yes

?

G1

<?, ?, ?, ?, ?, ?>

G0

<?, ?, ?, ?, ?, ?>

---

## Slide 46

![Slide 46](images/02-konsep-pembelajaran-2026/slide-46.jpg)

Candidate-Elimination
Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

S1

S2

< Sunny, Warm, Normal, Strong, Warm, Same >

< Sunny, Warm, ?,

Strong, Warm, Same >

?

S2: <Sunny, Warm, High, Strong, Warm, Same> =Yes

G2

<?, ?, ?, ?, ?, ?>

G1

<?, ?, ?, ?, ?, ?>

---

## Slide 47

![Slide 47](images/02-konsep-pembelajaran-2026/slide-47.jpg)

Candidate-Elimination < Sunny, Warm, ?, Strong, Warm, Same >
Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

S2

S3

< Sunny, Warm, ?, Strong, Warm, Same >

?

S3: <Rainy, Cold, High, Strong, Warm, Change> = No
G3

< Sunny, ?, ?, ?, ?, ? > <?,Warm,?,?,?,?> <?,?,?,?,?,Same>

G2

<?, ?, ?, ?, ?, ?>

---

## Slide 48

![Slide 48](images/02-konsep-pembelajaran-2026/slide-48.jpg)

Candidate-Elimination
< Sunny, Warm, ?, Strong, Warm, Same >
S
3

Data

Sky

AirTemp Humidity Wind

Water Forecast EnjoySport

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

< Sunny, Warm, ?, Strong, ?, ? >

S4

S4: <Sunny, Warm, High, Strong, Cool, Change> =Yes
G4

G3

?

< Sunny, ?, ?, ?, ?, ? > <?,Warm,?,?,?,?>

< Sunny, ?, ?, ?, ?, ? > <?,Warm,?,?,?,?> <?,?,?,?,?,Same>

---

## Slide 49

![Slide 49](images/02-konsep-pembelajaran-2026/slide-49.jpg)

Candidate-Elimination
< Sunny, Warm, ?, Strong, ?, ? >

S4

<Sunny, ?, ?,Strong, ?, ?>

G4

<Sunny, Warm, ?,?,?,?>

<?, Warm, ?,Strong, ?, ?>

< Sunny, ?, ?, ?, ?, ? > <?,Warm,?,?,?,?>

---

## Slide 50

![Slide 50](images/02-konsep-pembelajaran-2026/slide-50.jpg)

• Advantage
• Consider the negative data to strengthen the hypothesis

• Disadvantage
• If the data is not consistent, S and G can not match
• Difficult to implement in the programming

---

## Slide 51

![Slide 51](images/02-konsep-pembelajaran-2026/slide-51.jpg)

Data Konsisten
#

Cuaca

Temperatur

Kecepatan Angin

Berolah-raga

3

Hujan

Tinggi

Pelan

Tidak

5

Hujan

Tinggi

Kencang

Tidak

Attribut cuaca dan temperatur mempunyai nilai yang sama dalam satu keputusan (berolah-raga), maka data
ini adalah data yang konsisten.

#

Cuaca

Temperatur

Kecepatan Angin

Berolah-raga

1

Cerah

Normal

Pelan

Ya

2

Cerah

Tinggi

Pelan

Ya

4

Hujan

Normal

Kencang

Ya

6

Cerah

Normal

Pelan

Ya

Tidak satupun attibut yang mempunyai nilai yang sama dalam satu keputusan (berolah-raga), maka data ini
adalah data yang tidak konsisten.

---

## Slide 52

![Slide 52](images/02-konsep-pembelajaran-2026/slide-52.jpg)

Data Bias
#

Cuaca

Temperatur

Kecepatan Angin

Berolah-raga

1

Cerah

Normal

Pelan

Ya

2

Cerah

Normal

Pelan

Ya

3

Hujan

Normal

Pelan

Ya

4

Cerah

Normal

Pelan

Tidak

Perhatikan data ke 4, data ini mempunyai keputusan yang berbeda dengan data 1 dan data 2, tetapi
instance pada semua attributnya sama, sehingga data ini disebut dengan data bias.

---

## Slide 53

![Slide 53](images/02-konsep-pembelajaran-2026/slide-53.jpg)

Latihan Soal
1. Implementasikan Find-S dalam program! Buatlah dengan data
training dan data tes yang dinamis!
2. Implementasikan Candidate Elimination dalam program!

---

## Slide 54

![Slide 54](images/02-konsep-pembelajaran-2026/slide-54.jpg)

Referensi
• Modul Ajar Machine Learning, Entin Martiana, Ali
Ridho Barakbah, Nur Rosyid Mubtadaí, Politeknik
Elektronika Negeri Surabaya, 2013.
• Machine Learning, Tom Mitchell, McGraw-Hill. 2008.

---

## Slide 55

![Slide 55](images/02-konsep-pembelajaran-2026/slide-55.jpg)
