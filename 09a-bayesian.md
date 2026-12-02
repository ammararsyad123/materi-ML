# 9. Bayesian

> Sumber: `9. Bayesian_.pdf` — 33 slide

[← Daftar isi](README.md)

---

## Slide 1

![Slide 1](images/09a-bayesian/slide-01.jpg)

Machine Learning
Metode Bayesian
Entin Martiana
Knowledge Engineering Research Group
Soft Computing Laboratory
Department of Information and Computer Engineering
Politeknik Elektronika Negeri Surabaya

---

## Slide 2

![Slide 2](images/09a-bayesian/slide-02.jpg)

Konten
• Mengapa Metode Bayes
• Probabilitas Bersyarat
• Probabilitas Bersyarat dalam Data
• MAP Hyphotesis

---

## Slide 3

![Slide 3](images/09a-bayesian/slide-03.jpg)

Tujuan Instruksi Umum
Mahasiswa mampu menyelesaikan masalah – masalah
menggunakan metode mesin pembelajaran yang tepat
berdasarkan supervised, unsupervised dan
reinforcement learning, baik secara individu maupun
berkelompok/kerjasama tim.

---

## Slide 4

![Slide 4](images/09a-bayesian/slide-04.jpg)

Tujuan Instruksi Khusus
• Memahami metode naive Bayes
• Memahami metode Bayes Gaussian
• Mampu menerapkan Bayesian

---

## Slide 5

![Slide 5](images/09a-bayesian/slide-05.jpg)

Mengapa Metode Bayes
• Metode Find-S tidak dapat digunakan untuk data yang tidak konsisten
dan data yang bias, sehingga untuk bentuk data semacam ini salah
satu metode sederhana yang dapat digunakan adalah metode bayes.
• Metode Bayes ini merupakan metode yang baik di dalam mesin
pembelajaran berdasarkan data training, dengan menggunakan
probabilitas bersyarat sebagai dasarnya.

---

## Slide 6

![Slide 6](images/09a-bayesian/slide-06.jpg)

Probabilitas Bersyarat
S
X
XY
Y

P( X  Y )
P( X | Y ) 
P(Y )

Probabilitas X di dalam Y adalah probabilitas interseksi X dan Y dari
probabilitas Y, atau dengan bahasa lain P(X|Y) adalah prosentase
banyaknya X di dalam Y

---

## Slide 7

![Slide 7](images/09a-bayesian/slide-07.jpg)

Probabilitas Bersyarat Dalam Data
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

Banyaknya data berolah-raga=ya adalah 4 dari 6 data maka dituliskan

P(Olahraga=Ya) = 4/6
Banyaknya data cuaca=cerah dan berolah-raga=ya adalah 4 dari 6 data maka dituliskan

P(cuaca=cerah dan Olahraga=Ya) = 4/6

4/6
P(cuaca  cerah | olahraga  ya) 
1
4/6

---

## Slide 8

![Slide 8](images/09a-bayesian/slide-08.jpg)

Probabilitas Bersyarat Dalam Data
#

Cuaca

Temperatur

Berolahraga

1

cerah

normal

ya

2

cerah

tinggi

ya

3

hujan

tinggi

tidak

4

cerah

tinggi

tidak

5

hujan

normal

tidak

6

cerah

normal

ya

Banyaknya data berolah-raga=ya adalah 3 dari 6 data maka dituliskan

P(Olahraga=Ya) = 3/6
Banyaknya data cuaca=cerah, temperatur=normal dan berolah-raga=ya adalah 4 dari 6 data
maka dituliskan

P(cuaca=cerah, temperatur=normal, Olahraga=Ya) = 2/6

2/6
2
P(cuaca  cerah, temperatur  normal | olahraga  ya) 

3/ 6
3

---

## Slide 9

![Slide 9](images/09a-bayesian/slide-09.jpg)

Metode Bayes
X2

X1

Y

….

Xn

P(Y | X k )
P( X k | Y ) 
 P(Y | X i )
i

Keadaan Posteriror (Probabilitas Xk di dalam Y) dapat dihitung dari
keadaan prior (Probabilitas Y di dalam Xk dibagi dengan jumlah dari
semua probabilitas Y di dalam semua Xi)

---

## Slide 10

![Slide 10](images/09a-bayesian/slide-10.jpg)

MAP Hyphotesis
MAP (Maximum A propri Probability) Hypothesis menyatakan hipotesa
yang diambil berdasarkan nilai probabilitas berdasarkan kondisi prior
yang diketahui.

---

## Slide 11

![Slide 11](images/09a-bayesian/slide-11.jpg)

Contoh MAP Hypotheses
Diketahui hasil survey yang dilakukan sebuah lembaga kesehatan menyatakan bahwa 90%
penduduk di dunia menderita sakit paru-paru. Dari 90% penduduk yang sakit paru-paru ini 60%
adalah perokok, dan dari penduduk yang tidak menderita sakit paru-paru 20% perokok.
Fakta ini bisa didefinisikan dengan: X=sakit paru-paru dan Y=perokok.
Maka :

P(X) = 0.9
P(~X) = 0.1
P(Y|X) = 0.6  P(~Y|X) = 0.4
P(Y|~X) = 0.2  P(~Y|~X) = 0.8
Dengan metode bayes dapat dihitung:
P(Y|X).P(X) = (0.6) . (0.9) = 0.54
P(Y|~X) P(~X) = (0.2).(0.1) = 0.02
P({Y}|X) = 0.54/(0.54+0.02) = 0.96
P({Y}|~X) = 0.54/(0.54+0.02) = 0.04
Bila diketahui seseorang merokok, maka dia menderita sakit paru-paru karana P({Y}|X) lebih besar dari
P({Y}|~X). HMAP diartikan mencari probabilitas terbesar dari semua instance pada attribut target atau semua
kemungkinan keputusan.

---

## Slide 12

![Slide 12](images/09a-bayesian/slide-12.jpg)

Bayes Theorem
• Goal: To determine the most probable hypothesis, given the data D
plus any initial knowledge about the prior probabilities of the various
hypotheses in H.
• Prior probability of h, P(h): it reflects any background knowledge we
have about the chance that h is a correct hypothesis (before having
observed the data).
• Prior probability of D, P(D): it reflects the probability that training data
D will be observed given no knowledge about which hypothesis h
holds.
• Conditional Probability of observation D, P(D|h): it denotes the
probability of observing data D given some world in which hypothesis
h holds.

---

## Slide 13

![Slide 13](images/09a-bayesian/slide-13.jpg)

Bayes Theorem
• Posterior probability of h, P(h|D): it represents the probability that
h holds given the observed training data D. It reflects our confidence
that h holds after we have seen the training data D and it is the
quantity that Machine Learning researchers are interested in.
• Bayes Theorem allows us to compute P(h|D):
P(h|D)=P(D|h)P(h)/P(D)

---

## Slide 14

![Slide 14](images/09a-bayesian/slide-14.jpg)

Maximum A Posteriori (MAP) Hypothesis and Maximum
Likelihood
• Goal: To find the most probable hypothesis h from a set of candidate
hypotheses H given the observed data D.
• MAP Hypothesis, hMAP = argmax h ∈ H P(h|D)
= argmax h ∈ H P(D|h)P(h)/P(D)
= argmax h ∈ H P(D|h)P(h)
• If every hypothesis in H is equally probable a priori, we only need to
consider the likelihood of the data D given h, P(D|h). Then, hMAP
becomes the Maximum Likelihood,
hML= argmax h ∈ H P(D|h)

---

## Slide 15

![Slide 15](images/09a-bayesian/slide-15.jpg)

Bayes Optimal Classifier
• One great advantage of Bayesian Decision Theory is that it gives us
a lower bound on the classification error that can be obtained for a
given problem.
• Bayes Optimal Classification: The most probable classification of
a new instance is obtained by combining the predictions of all
hypotheses, weighted by their posterior probabilities:
argmaxvj∈Vhσ hi∈H P(vh|hi)P(hi|D)
where V is the set of all the values a classification can take and vj
is one possible such classification.
• Unfortunately, Bayes Optimal Classifier is usually too costly to apply!
==> Naïve Bayes Classifier

---

## Slide 16

![Slide 16](images/09a-bayesian/slide-16.jpg)

HMAP Dari Data Training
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

Asumsi:
Y = berolahraga,
X1 = cuaca,
X2 = temperatur,
X3 = kecepatan angin.
Fakta menunjukkan:
P(Y=ya) = 4/6  P(Y=tidak) = 2/6

---

## Slide 17

![Slide 17](images/09a-bayesian/slide-17.jpg)

HMAP Dari Data Training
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

Fakta:

P(X1=cerah|Y=ya) = 1, P(X1=cerah|Y=tidak) = 0
P(X3=kencang|Y=ya) = 1/4 , P(X3=kencang|Y=tidak) = 1/2

Apakah bila cuaca cerah
dan kecepatan angin
kencang, orang akan
berolahraga?

HMAP dari keadaan ini dapat dihitung dengan:
P( X1=cerah,X3=kencang | Y=ya )
= { P(X1=cerah|Y=ya).P(X3=kencang|Y=ya) } . P(Y=ya)
= { (1) . (1/4) } . (4/6) = 1/6
P( X1=cerah,X3=kencang | Y=tidak )
= { P(X1=cerah|Y=tidak).P(X3=kencang|Y=tidak) } . P(Y=tidak)
= { (0) . (1/2) } . (2/6) = 0
KEPUTUSAN ADALAH BEROLAHRAGA = YA

---

## Slide 18

![Slide 18](images/09a-bayesian/slide-18.jpg)

Naïve Bayes Algorithm
•

Naïve Bayes Algorithm (for discrete input attributes) has two phases

– 1. Learning Phase: Given a training set S,

Learning is easy, just create
probability tables.

For each target value of ci (ci  c1 ,  , c L )
ˆ (C  c )  estimate P(C  c ) with examples in S;
P
i
i

For every attribute value x jk of each attribute X j ( j  1,  , n; k  1,  , N j )
ˆ ( X  x |C  c )  estimate P( X  x |C  c ) with examples in S;
P
j
i
j
i
jk
jk

Output: conditional probability tables; for
– 2. Test Phase: Given an unknown instance
Look up tables to assign the label c* to X’ if

elements
Xj , N j  L
, X  ( a ,  , a )
1

n

ˆ (a |c* )    P
ˆ (a |c* )]P
ˆ (c * )  [ P
ˆ (a |c)    P
ˆ (a |c)]P
ˆ (c), c  c* , c  c ,  , c
[P
1
n
1
n
1
L
Classification is easy, just multiply probabilities

---

## Slide 19

![Slide 19](images/09a-bayesian/slide-19.jpg)

Tennis Example
•

Example: Play Tennis

---

## Slide 20

![Slide 20](images/09a-bayesian/slide-20.jpg)

The learning phase for tennis example
P(Play=Yes) = 9/14

P(Play=No) = 5/14
We have four variables, we calculate for each we calculate
the conditional probability table
Outlook

Play=Yes

Play=No

Sunny

2/9
4/9
3/9

3/5
0/5
2/5

Play=Yes

Play=No

Overcast
Rain

Humidity
High

3/9

4/5

Normal

6/9

1/5

Temperature

Play=Yes

Play=No

Hot

2/9
4/9
3/9

2/5
2/5
1/5

Mild
Cool

Wind

Play=Yes

Play=No

Strong

3/9
6/9

3/5
2/5

Weak

---

## Slide 21

![Slide 21](images/09a-bayesian/slide-21.jpg)

The test phase for the tennis example
•

Test Phase
– Given a new instance of variable values,
x’=(Outlook=Sunny, Temperature=Cool, Humidity=High, Wind=Strong)
– Given calculated Look up tables
P(Outlook=Sunny|Play=Yes) = 2/9

P(Outlook=Sunny|Play=No) = 3/5

P(Temperature=Cool|Play=Yes) = 3/9

P(Temperature=Cool|Play==No) = 1/5

P(Huminity=High|Play=Yes) = 3/9

P(Huminity=High|Play=No) = 4/5

P(Wind=Strong|Play=Yes) = 3/9

P(Wind=Strong|Play=No) = 3/5

P(Play=Yes) = 9/14

P(Play=No) = 5/14

– Use the MAP rule to calculate Yes or No
P(Yes|x’): [P(Sunny|Yes)P(Cool|Yes)P(High|Yes)P(Strong|Yes)]P(Play=Yes) = 0.0053
P(No|x’): [P(Sunny|No) P(Cool|No)P(High|No)P(Strong|No)]P(Play=No) = 0.0206

Given the fact P(Yes|x’) < P(No|x’), we label x’ to be “No”.

---

## Slide 22

![Slide 22](images/09a-bayesian/slide-22.jpg)

An Example of the Naïve Bayes Classifier
The weather data, with counts and probabilities
outlook

temperature

yes

no

sunny

2

3

overcast

4

rainy

humidity

yes

no

hot

2

2

0

mild

4

2

3

2

cool

3

1

sunny

2/9

3/5

hot

2/9

overcast

4/9

0/5

mild

rainy

3/9

2/5

cool

windy

yes

no

high

3

4

normal

6

2/5

high

4/9

2/5

normal

3/9

1/5

play

yes

no

yes

no

false

6

2

9

5

1

true

3

3

3/9

4/5

false

6/9

2/5

9/14

5/14

6/9

1/5

true

3/9

3/5

A new day
outlook

temperature

humidity

windy

play

sunny

cool

high

true

?

---

## Slide 23

![Slide 23](images/09a-bayesian/slide-23.jpg)

• Likelihood of yes

2 3 3 3
9
    
 0.0053
9 9 9 9 14
• Likelihood of no
3 1 4 3
5
    
 0.0206
5 5 5 5 14
• Therefore, the prediction is No

---

## Slide 24

![Slide 24](images/09a-bayesian/slide-24.jpg)

The Naive Bayes Classifier for Data Sets with
Numerical Attribute Values
• One common practice to handle numerical attribute values is to assume
normal distributions for numerical attributes.

---

## Slide 25

![Slide 25](images/09a-bayesian/slide-25.jpg)

The numeric weather data with summary statistics
outlook

temperature

humidity

windy

yes

no

yes

no

yes

no

sunny

2

3

83

85

86

85

overcast

4

0

70

80

96

90

rainy

3

2

68

65

80

70

64

72

65

95

69

71

70

91

75

80

75

70

72

90

81

75

play

yes

no

yes

no

false

6

2

9

5

true

3

3

9/14

5/14

sunny

2/9

3/5

mean

73

74.6

mean

79.1

86.2

false

6/9

2/5

overcast

4/9

0/5

std dev

6.2

7.9

std dev

10.2

9.7

true

3/9

3/5

rainy

3/9

2/5

---

## Slide 26

![Slide 26](images/09a-bayesian/slide-26.jpg)

• Let x1, x2, …, xn be the values of a numerical attribute in the training data
set.

1 n
   xi
n i 1
n
1
2
 xi   
 

n  1 i 1

f ( w) 


1
e
2 

 w   2
2

---

## Slide 27

![Slide 27](images/09a-bayesian/slide-27.jpg)

• For examples,
f temperature  66 | Yes  

1

2 6.2



e

 66  73 2
2  6.2 2

 0.0340

• Likelihood of Yes =

2
3
9
 0.0340  0.0221  
 0.000036
9
9 14

• Likelihood of No =

3
3
5
 0.0291  0.038  
 0.000136
5
5 14

---

## Slide 28

![Slide 28](images/09a-bayesian/slide-28.jpg)

Kelemahan Metode Bayes
• Metode Bayes hanya bisa digunakan untuk persoalan klasifikasi
dengan supervised learning.
• Metode Bayes memerlukan pengetahuan awal untuk dapat
mengambil suatu keputusan. Tingkat keberhasilan metode ini sangat
tergantung pada pengetahuan awal yang diberikan.

---

## Slide 29

![Slide 29](images/09a-bayesian/slide-29.jpg)

Beberapa Aplikasi Metode Bayes
• Menentukan diagnosa suatu penyakit berdasarkan data-data gejala (sebagai contoh hipertensi atau
sakit jantung).
• Mengenali buah berdasarkan fitur-fitur buah seperti warna, bentuk, rasa dan lain-lain
• Mengenali warna berdasarkan fitur indeks warna RGB
• Mendeteksi warna kulit (skin detection) berdarkan fitur warna chrominant
• Menentukan keputusan aksi (olahraga, art, psikologi) berdasarkan keadaan.
• Menentukan jenis pakaian yang cocok untuk keadaan-keadaan tertentu (seperti cuaca, musim,
temperatur, acara, waktu, tempat dan lain-lain)
• Menentukan ekspresi (sedih, gembira, dll) dari kalimat yang diucapkan

---

## Slide 30

![Slide 30](images/09a-bayesian/slide-30.jpg)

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

1. Implementasikan fase training untuk data training di atas!
2. Berilah fasilitas untuk memasukkan data test!
3. Berapa persen besarnya error yang terjadi jika data tersebut dimasukkan
pada fase training?

---

## Slide 31

![Slide 31](images/09a-bayesian/slide-31.jpg)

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

1. Implementasikan fase training untuk data training di atas!
2. Berilah fasilitas untuk memasukkan data test!
3. Berapa persen besarnya error yang terjadi jika data tersebut dimasukkan
pada fase training?

---

## Slide 32

![Slide 32](images/09a-bayesian/slide-32.jpg)

Referensi
• Modul Ajar Machine Learning, Entin Martiana, Ali
Ridho Barakbah, Nur Rosyid Mubtadaí, Politeknik
Elektronika Negeri Surabaya, 2013.
• Machine Learning, Tom Mitchell, McGraw-Hill. 2008.

---

## Slide 33

![Slide 33](images/09a-bayesian/slide-33.jpg)
