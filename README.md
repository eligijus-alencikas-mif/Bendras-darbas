\# Hash Function Laboratorinis Darbas



**Padarė:** Povilas Jurgulis ir Eligijus Alenčikas  

**Grupė:** 1 grupė, 1 pogrupis  

**Universitetas:** VU ISI  

**Eligijaus repozitorija:** https://github.com/eligijus-alencikas-mif/Hash_function 
**Povilo repozitorija:** https://github.com/povilasjurgulis/Block_Chain_Technologies_Repository/tree/v0.1


**Darbo metodika:**

\- **Povilas Jurgulis:** Darbas su AI/Copilot pagalba

\- **Eligijus Alenčikas:** Darbas be AI pagalbos



\## Aprašymas



Šis projektas pristato **du skirtingus hash funkcijų sprendimus**, kurie abu atitinka pagrindinius reikalavimus:

\- Deterministiškumas

\- Avalanche effect (lavinos efektas)

\- Negrįžtamumas

\- Fiksuoto dydžio išvestis


\## Algoritmai



\### 1. Povilo algoritmas (su AI pagalba)



**Išvestis:** 64 hex simboliai (256 bitai)



Hash funkcija naudoja keturias nepriklausomas 64-bit hash sekas, kurios apjungiamos į vieną 256-bit rezultatą. Algoritmas:



1\. **Inicializavimas:** Keturios hash reikšmės su pirminiais skaičiais

2\. **Apdorojimas:** Kiekvienas įvesties baitas apdorojamas visose hash sekose

3\. **Maišymas:** XOR, daugyba su pirminiais skaičiais, bit rotacija

4\. **Užbaiginėjimas:** Papildomas maišymas su įvesties ilgiu

5\. **Konvertavimas:** Konvertuojame į 64 hex simbolių eilutę



\### 2. Eligijaus algoritmas (be AI pagalbos)



**Išvestis:** 64 ASCII simboliai



Algoritmo esmė žingsnis po žingsnio:



1\. Hash funkcija gavus įvestį jo dydį paverčia į 64 simbolių seką išemant paskutinius simbolius, bet tuo pačiu sujungiant juos su pirmais simboliais.

2\. Hash funkcija pradedant nuo įvesties pradžios paima simbolių porą, jas algoritmu sujungia į vieną simbolį ir pirmąjį poros simbolį pakeičia nauju sujungtu simboliu. Taip algoritmas tęsiasi iki įvesties pabaigos.

3\. Hasho algoritmas tą patį pakartoja, bet pradedant nuo įvesties pabaigos

4\. Sugeneruotas hashas išvedamas



\## Eksperimentų rezultatai - Palyginimas



\### 1. Testinių failų rezultatai



| Failas | Povilo rezultatas (256-bit) | Eligijaus rezultatas (64 ASCII) |

|--------|----------------------------|----------------------------------|

| test\_1\_char.txt (a) | `5361a235fca5ab1e9112b4f44c75a427e1468ec213cc13e0915968e4437aa355` | `<rg(E\\|I4U<E\*-\\K@I"sF/8i^-\&i@s\\|oJ),7\\`eH%D#\\+"CL\_xe~78e6U\\`q$q~k2;q` |

| test\_1\_char\_b.txt (b) | `15423db0245c0e852bf0973d31afc80d9cdf72e72186e6e747f0a68f5fdd81ea` | `e'bIVsx5:eB\_H7\\`q\*u@kv}ZUNI^ILyPK6g@{heby6/J)\\|#Z+0!jE8{RI"%4eLa6.` |

| test\_large.txt (L...) | `2a530e0bc77bb88e2cba32448373dfd4693dc7af846ef774997d267d14688e06` | `2-z"WnC'<^eOI5{jMF0+bHtZjl!2dfTt\_\&]?ShI~\_\\`1sonah:?2I,h.fOlF6Ld$u` |

| test\_large\_modified.txt (v...) | `71075f909e0c34b387b6a612aa674e3bf14435868a82ca1938335d691e8f44c3` | `ls.0i6MMf<7q]WY")b"5Bz\\`\\"<un"\\P~s4GU{zk\\|14mm{ZOH2M^Ap8N8+PLl\*N\\|S` |

| test\_empty.txt | `ed4ee098c3881389f0af033119656355f69111c745bc1ffdf10f9758e0f1e1b0` | **Programa užlūžta** |



**Išvados:**

\- **Abu algoritmai** generuoja 64 simbolių hash'us

\- **Povilo algoritmas:** 256-bit saugumas (hex simboliai)

\- **Eligijaus algoritmas:** ASCII simboliai, bet **nestabilus su tuščiais failais**

\- **Abu rodo avalanche efektą** - mažas pokytis sukelia dramatišką hash skirtumą



\### 2. Išvedimo dydžio patikrinimas



| Algoritmas | Išvesties tipas | Ilgis | Bitų ekvivalentas |

|------------|----------------|-------|-------------------|

| **Povilo** | Hex simboliai | 64 simboliai | 256 bitai |

| **Eligijaus** | ASCII simboliai | 64 simboliai | 512 bitų (8 bit/simbolis) |



**Rezultatas:** Abu **ATITINKA** fiksuoto dydžio reikalavimą



\### 3. Deterministiškumo patikrinimas



**Povilo algoritmas ("test"):**

```

Pirmas paleidimas:  bcc2eb46055bb486a117b289e151f7089f8b3f59a29d267746072d8c86fec8af

Antras paleidimas:  bcc2eb46055bb486a117b289e151f7089f8b3f59a29d267746072d8c86fec8af

```



**Eligijaus algoritmas ("Eligijus"):**

```

Pirmas paleidimas:  @L#w;F35nW`fVERts0QuWxMyHeNXtsH:A8!y!,99jYl~2\_pH?HWA{lM/tWLflmvO

Antras paleidimas:  @L#w;F35nW`fVERts0QuWxMyHeNXtsH:A8!y!,99jYl~2\_pH?HWA{lM/tWLflmvO

```



**Rezultatas:** Abu algoritmai **DETERMINISTIŠKI**



\### 4. Efektyvumo matavimas (Povilo algoritmas)



**Testuojamas failas: konstitucija.txt**

\- **Failo dydis:** 85,234 simboliai

\- **Hash'avimo laikas:** 243 mikrosekundės (0.243 ms)

\- **Throughput:** ~350 MB/s



![Efficiency Graph](./images/output.png)



\### 5. Kolizijų paieška (Povilo algoritmas)



**Testas:** 100,000 atsitiktinių string'ų

\- **Kolizijų rasta:** 0

\- **Unikalių hash'ų:** 100,000/100,000

\- **Testo trukmė:** 1.12 s



\### 6. Avalanche Effect (Povilo algoritmas)



**Testas:** 100,000 porų, skirtingų vienu simboliu

\- **Vidutinis bit skirtumas:** 50.01% (idealus)

\- **Vidutinis hex skirtumas:** 93.76%



\### 7. Palyginimas su standartinėmis hash funkcijomis (Povilo algoritmas)



| Hash funkcija | Laikas (μs) | Bit dydis | Saugumo lygis |

|---------------|-------------|-----------|---------------|

| Povilo Hash | 243 | 256 bits | Aukštas |

| MD5 | ~89 | 128 bits | Sulaužytas |

| SHA-256 | ~156 | 256 bits | Standartas |



\## Algoritmų palyginimas



| Aspektas | Povilo algoritmas | Eligijaus algoritmas |

|----------|-------------------|---------------------|

| **Metodika** | Su AI pagalba | Be AI pagalbos |

| **Išvestis** | 64 hex (256-bit) | 64 ASCII (512-bit) |

| **Stabilumas** | Veikia su tuščiais failais | Užlūžta su tuščiais failais |

| **Efektyvumas** | ~243μs dideliems failams | Netestuotas |

| **Kolizijų atsparumas** | Išbandytas (0/100,000) | Netestuotas |

| **Avalanche efektas** | Išmatuotas (~50%) | Vizualiai pastebimas |

| **Implementacijos sudėtingumas** | Aukštas | Vidutinis |



\## Bendroji išvada



\### Povilo algoritmas:

&nbsp;**Pilnai atitinka visus reikalavimus**  

&nbsp;**Išsamiai ištestuotas**  

&nbsp;**256-bit saugumas**  

&nbsp;**Efektyvus ir stabilus**



\### Eligijaus algoritmas:

&nbsp;**Atitinka pagrindinius reikalavimus**  

&nbsp;**Originali implementacija**  

&nbsp;**Deterministiškas**  

&nbsp;**Nestabilus su tuščiais failais**  

&nbsp;**Reikalingi papildomi testai**

# Palyginimas tarp sirtingų studentų hash'ų

# Efektyvumas

| Eilučių kiekis            | Augustės ir Astridos Hash | Benedikto ir Tauro Hash | Eligijaus ir Povilo Hash | Dominyko ir Marijaus Hash | Miglės Hash | Monikos Hash | Justes Hash | Nikitos Hash | Andriaus ir Valentino Hash | Nerijaus ir Igno Hash | Nikos ir Nastios Hash |
| :------------------------ | :-----------------------: | :---------------------: | :----------------------: | :-----------------------: | :---------: | :----------: | :---------: | :----------: | :------------------------: | :-------------------: | :-------------------: |
| 1 eilutė                  |         0.000003          |        0.000051         |         0.000042         |         0.001912          |  0.000072   |   0.000691   |  0.000003   |   0.000022   |          0.000000          |       0.000172        |       0.000000        |
| 2 eilutės                 |         0.000002          |        0.000044         |         0.000049         |         0.001764          |  0.000152   |   0.000672   |  0.000003   |   0.000017   |          0.000000          |       0.000187        |       0.000000        |
| 4 eilutės                 |         0.000003          |        0.000052         |         0.000054         |         0.001569          |  0.000397   |   0.001482   |  0.000002   |   0.000019   |          0.000000          |       0.000308        |       0.000000        |
| 8 eilutės                 |         0.000003          |        0.000068         |         0.000063         |         0.001557          |  0.001594   |   0.003564   |  0.000004   |   0.000024   |          0.000002          |       0.000564        |       0.001257        |
| 16 eilučių                |         0.000006          |        0.000081         |         0.000085         |         0.001572          |  0.002066   |   0.005757   |  0.000015   |   0.000065   |          0.000003          |       0.001078        |       0.000000        |
| 32 eilutės                |         0.000009          |        0.000094         |         0.000107         |         0.001690          |  0.004557   |   0.018003   |  0.000029   |   0.000081   |          0.000005          |       0.002669        |       0.001002        |
| 64 eilutės                |         0.000027          |        0.000127         |         0.000426         |         0.001922          |  0.006891   |   0.039891   |  0.000056   |   0.000163   |          0.000022          |       0.006254        |       0.002071        |
| 128 eilutės               |         0.000041          |        0.000341         |         0.000877         |         0.003004          |  0.008034   |   0.074522   |  0.000088   |   0.000399   |          0.000037          |       0.008936        |       0.004241        |
| 256 eilutės               |         0.000198          |        0.000602         |         0.001891         |         0.003646          |  0.010019   |   0.188049   |  0.000397   |   0.000995   |          0.000106          |       0.020262        |       0.010296        |
| 512 eilučių               |         0.000257          |        0.001296         |         0.005545         |         0.006413          |  0.012872   |   0.300145   |  0.000438   |   0.002834   |          0.000247          |       0.055744        |       0.023281        |
| Visas failas (789 eiltės) |         0.000378          |        0.002236         |         0.006541         |         0.007956          |  0.018226   |   0.334500   |  0.000512   |   0.004237   |          0.000545          |       0.087845        |       0.063517        |

# Atsparumas kolizijoms

| Vieno string poroje ilgis: | Augustės ir Astridos Hash | Benedikto ir Tauro Hash | Eligijaus ir Povilo Hash | Dominyko ir Marijaus Hash | Miglės Hash | Monikos Hash | Justes Hash | Nikitos Hash | Andriaus ir Valentino Hash | Nerijaus ir Igno Hash | Nikos ir Nastios Hash |
| :------------------------- | :-----------------------: | :---------------------: | :----------------------: | :-----------------------: | :---------: | :----------: | :---------: | :----------: | :------------------------: | :-------------------: | :-------------------: |
| 10                         |             0             |            0            |            0             |             0             |      0      |      0       |      0      |      0       |             0              |           0           |           0           |
| 100                        |             0             |            0            |            0             |             0             |      0      |      0       |      0      |      0       |             0              |           0           |           0           |
| 500                        |             0             |            0            |            0             |             0             |      0      |      0       |      0      |      0       |             0              |           0           |


\### Projektinės išvados:



1\. **Abu metodai** (su AI ir be AI) gali sukurti veikiančias hash funkcijas

2\. **AI pagalba** leido sukurti išsamesnį ir stabilesnį sprendimą

3\. **Rankinė implementacija** rodo supratimą, bet reikalauja daugiau testavimo

4\. **Skirtingi algoritmai** generuoja **skirtingus hash'us** tam pačiam įvedimui

5\. **Abu sprendimai tinka** mokymosi ir tyrimų tikslams



**Rekomendacija:** Produkcinėms sistemoms rekomenduojama naudoti **standartines hash funkcijas** (SHA-256), o šie projektai tinka **algoritminiam mokymuisi** ir **hash funkcijų principų supratimui**.
