# Logbook 9 - Secret-Key Encryption Lab

## Task 1 - Frequency Analysis

### Step 1 - Generate The Encryption Key

To generate the encryption key used for this monoalphabetic substitution, the following Python script was used:

```py
#!/bin/env python3

import random

s = "abcdefghijklmnopqrstuvwxyz"
list = random.sample(s, len(s))
key = ''.join(list)
print(key)
```

Result:

```bash
[12/03/25]seed@VM:~/.../Files$ python3 key.py
amytbdezwcluqsihfpnjkxovrg
```

### Step 2 - Simplify The Original Article

article.txt

```txt
A Casa Branca divulgou esta quarta-feira as primeiras imagens da visita de Cristiano Ronaldo à Casa Branca, em Washington D.C., realizada esta terça-feira.

No vídeo, publicado na rede social Instagram, Ronaldo e Georgina caminham ao lado de Donald Trump na galeria de retratos presidenciais.
```

```bash
[12/03/25]seed@VM:~/.../Files$ tr [:upper:] [:lower:] < article.txt > lowercase.txt
```

lowercase.txt

```txt
a casa branca divulgou esta quarta-feira as primeiras imagens da visita de cristiano ronaldo à casa branca, em washington d.c., realizada esta terça-feira.

no vídeo, publicado na rede social instagram, ronaldo e georgina caminham ao lado de donald trump na galeria de retratos presidenciais.
```

```bash
[12/03/25]seed@VM:~/.../Files$ tr -cd '[a-z][\n][:space:]' < lowercase.txt > plaintext.txt
```

plaintext.txt

```txt
a casa branca divulgou esta quartafeira as primeiras imagens da visita de cristiano ronaldo  casa branca em washington dc realizada esta terafeira

no vdeo publicado na rede social instagram ronaldo e georgina caminham ao lado de donald trump na galeria de retratos presidenciais
```

### Step 3 - Encypting the Files

Using the key from step 1, we have encrypted the plaintext file:

```bash
[12/03/25]seed@VM:~/.../Files$ tr 'abcdefghijklmnopqrstuvwxyz' 'amytbdezwcluqsihfpnjkxovrg' < plaintext.txt > ciphertext.txt
```

ciphertext.txt

```txt
a yana mpasya twxkueik bnja fkapjadbwpa an hpwqbwpan wqaebsn ta xwnwja tb ypwnjwasi pisauti  yana mpasya bq oanzwsejis ty pbauwgata bnja jbpadbwpa

si xtbi hkmuwyati sa pbtb niywau wsnjaepaq pisauti b ebipewsa yaqwszaq ai uati tb tisaut jpkqh sa eaubpwa tb pbjpajin hpbnwtbsywawn
```

## Steps to decipher the article:

To break the monoalphabetic substitution cipher, we began by generating n-gram statistics using the provided `freq.py` script. 

The output revealed the most frequent 1-grams, 2-grams, and 3-grams in the ciphertext. These frequencies can be compared directly with known English letter and digram/trigram distributions.

The top results were:

- **1-grams:** n, y, v, …
- **2-grams:** yt, tn, mu, …
- **3-grams:** ytn, vup, mur, …


In English, the most frequent letters are **E**, **T**, **A**, **O**, etc.  
Using this as a starting point, we mapped the most common ciphertext symbols to their likely plaintext equivalents:

- ciphertext **n** → plaintext **E**
- ciphertext **y** → plaintext **T**
- ciphertext **v** → plaintext **A**
- ciphertext **x** → plaintext **O**

```bash
[12/03/25]seed@VM:~/.../Files$ tr 'y' 'T' < ciphertext.txt > out1.txt
[12/03/25]seed@VM:~/.../Files$ tr 'n' 'E' < out1.txt > out2.txt
[12/03/25]seed@VM:~/.../Files$ tr 'x' 'O' < out2.txt > out3.txt
[12/03/25]seed@VM:~/.../Files$ tr 'v' 'A' < out3.txt > out4.txt
```


These initial hypotheses allowed us to begin deciphering the text. Once a few plaintext letters were identified, we used **bigram** and **trigram** frequency patterns to refine and expand the mapping. Several common English patterns appeared clearly in the ciphertext, enabling further substitutions:

- `ytn` → `T_E` → **THE** ⇒ ciphertext **t** → plaintext **H**
- `vup` → `A_D` → **AND** ⇒ ciphertext **p** → **D**, ciphertext **u** → **N**
- `xzy` → `O_T` → **OUT** ⇒ ciphertext **z** → **U**
- `mu`  → `_N` → **IN**  ⇒ ciphertext **m** → **I**
- `nh`  → `E_` → **ER**  ⇒ ciphertext **h** → **R**

```bash
[12/03/25]seed@VM:~/.../Files$ tr 't' 'H' < out4.txt > out5.txt
[12/03/25]seed@VM:~/.../Files$ tr 'u' 'N' < out5.txt > out6.txt
[12/03/25]seed@VM:~/.../Files$ tr 'z' 'U' < out6.txt > out7.txt
[12/03/25]seed@VM:~/.../Files$ tr 'm' 'I' < out7.txt > out8.txt
[12/03/25]seed@VM:~/.../Files$ tr 'h' 'R' < out8.txt > out9.txt
````

These progressively recovered mappings formed an increasingly complete substitution table, making the remainder of the ciphertext easier to decode.
Longer recognizable fragments allowed even more substitutions:

- `jUEqTION` → **QUESTION** ⇒ ciphertext **j** → **Q**, **q** → **S**
- `OSaARS`   → **OSCARS**   ⇒ ciphertext **a** → **C**
- `SUNDAd`   → **SUNDAY**   ⇒ ciphertext **d** → **Y**
- `AgOUT`    → **ABOUT**    ⇒ ciphertext **g** → **B**
- `RIrHT`    → **RIGHT**    ⇒ ciphertext **r** → **G**
- `AbTER`    → **AFTER**    ⇒ ciphertext **b** → **F**
- `AlARDS`   → **AWARDS**   ⇒ ciphertext **l** → **W**
- `DEcISE`   → **DEMISE**   ⇒ ciphertext **c** → **M**
- `AeeARENT` → **APPARENT** ⇒ ciphertext **e** → **P**
- `oUBIiANT` → **JUBILANT** ⇒ ciphertext **i** → **L**, **o** → **J**
- `BLACs`    → **BLACKS**   ⇒ ciphertext **s** → **K**
- `fOCAL`    → **VOCAL**    ⇒ ciphertext **f** → **V**
- `EkTRA`    → **EXTRA**    ⇒ ciphertext **k** → **X**

```bash
[12/03/25]seed@VM:~/.../Files$ tr 'j' 'Q' < out9.txt  > out10.txt
[12/03/25]seed@VM:~/.../Files$ tr 'q' 'S' < out10.txt > out11.txt
[12/03/25]seed@VM:~/.../Files$ tr 'a' 'C' < out11.txt > out12.txt
[12/03/25]seed@VM:~/.../Files$ tr 'd' 'Y' < out12.txt > out13.txt
[12/03/25]seed@VM:~/.../Files$ tr 'g' 'B' < out13.txt > out14.txt
[12/03/25]seed@VM:~/.../Files$ tr 'r' 'G' < out14.txt > out15.txt
[12/03/25]seed@VM:~/.../Files$ tr 'b' 'F' < out15.txt > out16.txt
[12/03/25]seed@VM:~/.../Files$ tr 'l' 'W' < out16.txt > out17.txt
[12/03/25]seed@VM:~/.../Files$ tr 'c' 'M' < out17.txt > out18.txt
[12/03/25]seed@VM:~/.../Files$ tr 'e' 'P' < out18.txt > out19.txt
[12/03/25]seed@VM:~/.../Files$ tr 'i' 'L' < out19.txt > out20.txt
[12/03/25]seed@VM:~/.../Files$ tr 'o' 'J' < out20.txt > out21.txt
[12/03/25]seed@VM:~/.../Files$ tr 's' 'K' < out21.txt > out22.txt
[12/03/25]seed@VM:~/.../Files$ tr 'f' 'V' < out22.txt > out23.txt
[12/03/25]seed@VM:~/.../Files$ tr 'k' 'X' < out23.txt > out24.txt

```



```

Result:

```txt
THE OSCARS TURN  ON SUNDAY WHICH SEEMS ABOUT RIGHT AFTER THIS LONG STRANGE
AWARDS TRIP THE BAGGER FEELS LIKE A NONAGENARIAN TOO

THE AWARDS RACE WAS BOOKENDED BY THE DEMISE OF HARVEY WEINSTEIN AT ITS OUTSET
AND THE APPARENT IMPLOSION OF HIS FILM COMPANY AT THE END AND IT WAS SHAPED BY
THE EMERGENCE OF METOO TIMES UP BLACKGOWN POLITICS ARMCANDY ACTIVISM AND
A NATIONAL CONVERSATION AS BRIEF AND MAD AS A FEVER DREAM ABOUT WHETHER THERE
OUGHT TO BE A PRESIDENT WINFREY THE SEASON DIDNT JUST SEEM EXTRA LONG IT WAS
EXTRA LONG BECAUSE THE OSCARS WERE MOVED TO THE FIRST WEEKEND IN MARCH TO
AVOID CONFLICTING WITH THE CLOSING CEREMONY OF THE WINTER OLYMPICS THANKS
PYEONGCHANG

ONE BIG QUESTION SURROUNDING THIS YEARS ACADEMY AWARDS IS HOW OR IF THE
CEREMONY WILL ADDRESS METOO ESPECIALLY AFTER THE GOLDEN GLOBES WHICH BECAME
A JUBILANT COMINGOUT PARTY FOR TIMES UP THE MOVEMENT SPEARHEADED BY
POWERFUL HOLLYWOOD WOMEN WHO HELPED RAISE MILLIONS OF DOLLARS TO FIGHT SEXUAL
HARASSMENT AROUND THE COUNTRY

SIGNALING THEIR SUPPORT GOLDEN GLOBES ATTENDEES SWATHED THEMSELVES IN BLACK
SPORTED LAPEL PINS AND SOUNDED OFF ABOUT SEXIST POWER IMBALANCES FROM THE RED
CARPET AND THE STAGE ON THE AIR E WAS CALLED OUT ABOUT PAY INEQUITY AFTER
ITS FORMER ANCHOR CATT SADLER QUIT ONCE SHE LEARNED THAT SHE WAS MAKING FAR
LESS THAN A MALE COHOST AND DURING THE CEREMONY NATALIE PORTMAN TOOK A BLUNT
AND SATISFYING DIG AT THE ALLMALE ROSTER OF NOMINATED DIRECTORS HOW COULD
THAT BE TOPPED

AS IT TURNS OUT AT LEAST IN TERMS OF THE OSCARS IT PROBABLY WONT BE

WOMEN INVOLVED IN TIMES UP SAID THAT ALTHOUGH THE GLOBES SIGNIFIED THE
INITIATIVES LAUNCH THEY NEVER INTENDED IT TO BE JUST AN AWARDS SEASON
CAMPAIGN OR ONE THAT BECAME ASSOCIATED ONLY WITH REDCARPET ACTIONS INSTEAD
A SPOKESWOMAN SAID THE GROUP IS WORKING BEHIND CLOSED DOORS AND HAS SINCE
AMASSED  MILLION FOR ITS LEGAL DEFENSE FUND WHICH AFTER THE GLOBES WAS
FLOODED WITH THOUSANDS OF DONATIONS OF  OR LESS FROM PEOPLE IN SOME
COUNTRIES


NO CALL TO WEAR BLACK GOWNS WENT OUT IN ADVANCE OF THE OSCARS THOUGH THE
MOVEMENT WILL ALMOST CERTAINLY BE REFERENCED BEFORE AND DURING THE CEREMONY
ESPECIALLY SINCE VOCAL METOO SUPPORTERS LIKE ASHLEY JUDD LAURA DERN AND
NICOLE KIDMAN ARE SCHEDULED PRESENTERS

ANOTHER FEATURE OF THIS SEASON NO ONE REALLY KNOWS WHO IS GOING TO WIN BEST
PICTURE ARGUABLY THIS HAPPENS A LOT OF THE TIME INARGUABLY THE NAILBITER
NARRATIVE ONLY SERVES THE AWARDS HYPE MACHINE BUT OFTEN THE PEOPLE FORECASTING
THE RACE SOCALLED OSCAROLOGISTS CAN MAKE ONLY EDUCATED GUESSES

THE WAY THE ACADEMY TABULATES THE BIG WINNER DOESNT HELP IN EVERY OTHER
CATEGORY THE NOMINEE WITH THE MOST VOTES WINS BUT IN THE BEST PICTURE
CATEGORY VOTERS ARE ASKED TO LIST THEIR TOP MOVIES IN PREFERENTIAL ORDER IF A
MOVIE GETS MORE THAN  PERCENT OF THE FIRSTPLACE VOTES IT WINS WHEN NO
MOVIE MANAGES THAT THE ONE WITH THE FEWEST FIRSTPLACE VOTES IS ELIMINATED AND
ITS VOTES ARE REDISTRIBUTED TO THE MOVIES THAT GARNERED THE ELIMINATED BALLOTS
SECONDPLACE VOTES AND THIS CONTINUES UNTIL A WINNER EMERGES

IT IS ALL TERRIBLY CONFUSING BUT APPARENTLY THE CONSENSUS FAVORITE COMES OUT
AHEAD IN THE END THIS MEANS THAT ENDOFSEASON AWARDS CHATTER INVARIABLY
INVOLVES TORTURED SPECULATION ABOUT WHICH FILM WOULD MOST LIKELY BE VOTERS
SECOND OR THIRD FAVORITE AND THEN EQUALLY TORTURED CONCLUSIONS ABOUT WHICH
FILM MIGHT PREVAIL

IN  IT WAS A TOSSUP BETWEEN BOYHOOD AND THE EVENTUAL WINNER BIRDMAN
IN  WITH LOTS OF EXPERTS BETTING ON THE REVENANT OR THE BIG SHORT THE
PRIZE WENT TO SPOTLIGHT LAST YEAR NEARLY ALL THE FORECASTERS DECLARED LA
LA LAND THE PRESUMPTIVE WINNER AND FOR TWO AND A HALF MINUTES THEY WERE
CORRECT BEFORE AN ENVELOPE SNAFU WAS REVEALED AND THE RIGHTFUL WINNER
MOONLIGHT WAS CROWNED

THIS YEAR AWARDS WATCHERS ARE UNEQUALLY DIVIDED BETWEEN THREE BILLBOARDS
OUTSIDE EBBING MISSOURI THE FAVORITE AND THE SHAPE OF WATER WHICH IS
THE BAGGERS PREDICTION WITH A FEW FORECASTING A HAIL MARY WIN FOR GET OUT

BUT ALL OF THOSE FILMS HAVE HISTORICAL OSCARVOTING PATTERNS AGAINST THEM THE
SHAPE OF WATER HAS  NOMINATIONS MORE THAN ANY OTHER FILM AND WAS ALSO
NAMED THE YEARS BEST BY THE PRODUCERS AND DIRECTORS GUILDS YET IT WAS NOT
NOMINATED FOR A SCREEN ACTORS GUILD AWARD FOR BEST ENSEMBLE AND NO FILM HAS
WON BEST PICTURE WITHOUT PREVIOUSLY LANDING AT LEAST THE ACTORS NOMINATION
SINCE BRAVEHEART IN  THIS YEAR THE BEST ENSEMBLE SAG ENDED UP GOING TO
THREE BILLBOARDS WHICH IS SIGNIFICANT BECAUSE ACTORS MAKE UP THE ACADEMYS
LARGEST BRANCH THAT FILM WHILE DIVISIVE ALSO WON THE BEST DRAMA GOLDEN GLOBE
AND THE BAFTA BUT ITS FILMMAKER MARTIN MCDONAGH WAS NOT NOMINATED FOR BEST
DIRECTOR AND APART FROM ARGO MOVIES THAT LAND BEST PICTURE WITHOUT ALSO
EARNING BEST DIRECTOR NOMINATIONS ARE FEW AND FAR BETWEEN
```

## Task 2 - Encryption using Different Ciphers and Modes

In this task we needed to cypher a text file using different ciphers.

### Fisrt Cipher

First cipher we used was the -aes-256-ctr , for the key we mantained the examples given Key and initialization vector.
After encripting we also decipher the output text and check if it is the same as the inputed file.

```bash
[12/03/25]seed@VM:~/.../Files$ openssl enc -aes-256-ctr -e -in plain.txt -out cipher.bin \-K 00112233445566778889aabbccddeeff \-iv 0102030405060708
hex string is too short, padding with zero bytes to length
hex string is too short, padding with zero bytes to length
[12/03/25]seed@VM:~/.../Files$ openssl enc -aes-256-ctr -d -in cipher.bin -out d1.txt \-K 00112233445566778889aabbccddeeff \-iv 0102030405060708
hex string is too short, padding with zero bytes to length
hex string is too short, padding with zero bytes to length
[12/03/25]seed@VM:~/.../Files$ diff d1.txt plain.txt
```

### Second Cipher

This time around we used not only a different cypher but we also incremented the key and initialization vector to work for this cipher without the need to padd this with zeros. Since the encription mode uses 128 bits, corresponds to 32 hex charcaters and the since the encriptation block is 128 bytes we also use 32 hex charcater size string.

```bash
[12/03/25]seed@VM:~/.../Files$ openssl enc -camellia-128-cfb -e -in plain.txt -out cipher.bin -K 00112233445566778889aabbccddeef1 \-iv 01020304050607481922565637373856
[12/03/25]seed@VM:~/.../Files$ openssl enc -camellia-128-cfb -d -in cipher.bin -out d2.txt -K 00112233445566778889aabbccddeef1 \-iv 01020304050607481922565637373856
[12/03/25]seed@VM:~/.../Files$ diff plain.txt d2.txt
```

### Third Cipher

Unlike the other ciphers this one does not use a initialization vector.

```bash
[12/03/25]seed@VM:~/.../Files$ openssl enc -rc4-40 -e -in plain.txt -out cipher.bin -K 12345678a7
[12/03/25]seed@VM:~/.../Files$ openssl enc -rc4-40 -d -in cipher.bin -out d2.txt -K 12345678a7
[12/03/25]seed@VM:~/.../Files$ diff plain.txt d2.tx
```

#### Each Cipher In Depth

- -aes-256-ctr: Advanced Encryption Standard is a block symmetric key encryption cipher,, that is data is defined by blocks before encryption and that the same key is used both for encrypting and decrypting data.The cipher mode used is Counter, turns a block cypher into a stream cypher, it generates the next keystram block by encrypting sucessive values of a "counter".
A unique nonce (counter start value) must be used for each encryption.

- -camellia-128-cfb: Also a symmetric key block cypher in operation mode Cipher feedback, it uses an initialization vector. In this mode the previous ciphertext block is encrypted and the output is XORed with the current plaintext block to create the current ciphertext block.

- -rc4-40: A stream cipher algorithm, that encrypts a byte at a time an uses a 40-bit key to encrypt the data.

For this task we use the following plain text:

```txt
A literatura tem a fascinante capacidade de criar sittações extremas para for-
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

### Using aes-128-ecb

Since aes-128-ecb uses Eletronic CodeBook it only needs the key argument, in this mode the plain text blocks are encrypted using the same key.

```bash
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-ecb -e  -in plain.txt -out cipher.bin \-K  00112233445566778889aabbccddeeff
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-ecb -e  -in cipher.bin -out d1.txt  \-K  00112233445566778889aabbccddeeff
[12/04/25]seed@VM:~/.../Files$ diff d1.txt plain.txt
Binary files d1.txt and plain.txt differ
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-ecb -d  -in cipher.bin -out d1.txt  \-K  00112233445566778889aabbccddeeff
[12/04/25]seed@VM:~/.../Files$ diff d1.txt plain.txt
[12/04/25]seed@VM:~/.../Files$
```

### Using aes-128-cbc

This cipher mode is Cipher Block Chaining to not present repetition in the ciphered text. It uses an initialization vector for the first block and Xors the previous blocks with the plain text before encrypting using the key.

```bash
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-cbc  -e  -in plain.txt -out cipher.bin  \-K  00112233445566778889aabbccddeeff  \-iv 123152272
hex string is too short, padding with zero bytes to length
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-cbc  -d  -in cipher.bin -out d1.txt  \-K  00112233445566778889aabbccddeeff  \-iv 123152272
hex string is too short, padding with zero bytes to length
[12/04/25]seed@VM:~/.../Files$ diff d1.txt plain.txt

```

### Using aes-128-ctr

In Counter mode, it is necessary to have both a key and an initialization vector (IV). The IV is used as the starting point for the counter, which is then encrypted using the key to produce a unique keystream block for each block of data.

```bash
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-ctr  -e  -in plain.txt -out cipher.bin  \-K  00112233445566778889aabbccddeeff  \-iv 123152272
hex string is too short, padding with zero bytes to length
[12/04/25]seed@VM:~/.../Files$ openssl enc -aes-128-ctr  -d  -in cipher.bin -out d1.txt  \-K  00112233445566778889aabbccddeeff  \-iv 123152272
hex string is too short, padding with zero bytes to length
[12/04/25]seed@VM:~/.../Files$ diff d1.txt plain.txt

```

The principal difference between Counter mode and the remaining modes is the fact the cipher is a Stream cipher, it does not cipher the text directly and it does not depend on the previous blocks.

## Task 5: Error Propagation - Corrupted Cipher Text

plain.txt size (1451 bytes):

```bash
[12/04/25]seed@VM:~/.../Task5$ ls -l plain.txt
-rw-rw-r-- 1 seed seed 1451 Dec  4 10:38 plain.txt
```

Original content:

```txt
A literatura tem a fascinante capacidade de criar situações extremas para for-
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

### Using ECB Encryption

Encrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-ecb -e -in plain.txt -out cipher.ecb.bin -K 00112233445566778889aabbccddeeff
```

Manually changed the 54th byte (from 0b10101111 to 0b10101110)

![image](assets/logbook9/task5-1.png)

Decrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-ecb -d -in cipher.ecb.bin -out plain.ecb.txt -K 00112233445566778889aabbccddeeff
```

Result:

```txt
A literatura tem a fascinante capacidade de cria�I)����Y`V�N]�$tremas para for-
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

Difference:

```bash
[12/04/25]seed@VM:~/.../Task5$ diff plain.txt plain.ecb.txt
1c1
< A literatura tem a fascinante capacidade de criar situações extremas para for-
---
> A literatura tem a fascinante capacidade de cria�I)����Y`V�N]�$tremas para for-
[12/04/25]seed@VM:~/.../Task5$ cmp -l plain.txt plain.ecb.txt | wc -l
16
```

### Using CBC Encryption

Encrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-cbc -e -in plain.txt -out cipher.cbc.bin -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Manually changed the 54th byte (from 0b00010100 to 0b00010101)

![image](assets/logbook9/task5-2.png)

Decrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-cbc -d -in cipher.cbc.bin -out plain.cbc.txt -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Result:

```txt
A literatura tem a fascinante capacidade de cria7�d�խ�imP�㳅4tremar para for-
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

Difference:

```bash
[12/04/25]seed@VM:~/.../Task5$ diff plain.txt plain.cbc.txt
1c1
< A literatura tem a fascinante capacidade de criar situações extremas para for-
---
> A literatura tem a fascinante capacidade de cria7�d�խ�imP�㳅4tremar para for-
[12/04/25]seed@VM:~/.../Task5$ cmp -l plain.txt plain.cbc.txt | wc -l
17
```

### Using CFB Encryption

Encrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-cfb -e -in plain.txt -out cipher.cfb.bin -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Manually changed the 54th byte (from 0b01001111 to 0b01001110)

![image](assets/logbook9/task5-3.png)

Decrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-cfb -d -in cipher.cfb.bin -out plain.cfb.txt -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Result:

```txt
A literatura tem a fascinante capacidade de criar sittações ex�s�c;�1g>�tu�
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

Difference:

```bash
[12/04/25]seed@VM:~/.../Task5$ diff plain.txt plain.cfb.txt
1c1
< A literatura tem a fascinante capacidade de criar situações extremas para for-
---
> A literatura tem a fascinante capacidade de criar sittações ex�s�c;�1g>�tu�
[12/04/25]seed@VM:~/.../Task5$ cmp -l plain.txt plain.cfb.txt | wc -l
17
```

### Using OFB Encryption

Encrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-ofb -e -in plain.txt -out cipher.ofb.bin -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Manually changed the 54th byte (from 0b01100111 to 0b01100110)

![image](assets/logbook9/task5-4.png)

Decrypting the file:

```bash
[12/04/25]seed@VM:~/.../Task5$ openssl enc -aes-128-ofb -d -in cipher.ofb.bin -out plain.ofb.txt -K 00112233445566778889aabbccddeeff -iv 74839675624154657689078654365714
```

Result:

```txt
A literatura tem a fascinante capacidade de criar sittações extremas para for-
çar o leitor a ponderar sobre a realidade que o cerca. Mais do que entreter,
há na literatura uma vocação para provocar a reflexão do leitor. Diante disso,
o presente trabalho busca analisar a obra Ensaio sobre a cegueira (1995), do
escritor português José Saramago. A escolha do autor justifica-se pelo fato
dela retratar a condição do ser humano sob uma ótica de uma sociedade
autoritária, em que a opinião, posição e a vergonha do outro já não interessa
mais. Os valores e costumes mudaram, o indivíduo agora é outro, e tudo isso
precisa ser assimilado para que uma nova sociedade possa surgir. Para isso,
esse trabalho analisa a obra sobre duas perspectivas: o papel do indivíduo
na nova condição surgida e a sua relação com o “outro”, à luz do conceito de
dialogismo proposta por Bakhtin; e as críticas que o autor faz à sociedade
atual, questionando os valores por ela priorizados e os que passam a ser prio-
rizados a partir da formação da nova sociedade. A análise fundamentou-se
nas teorias de m. Bakhtin (1988), Fiorin (2017), Conrado (2006 e 2011) e de
Kunz, Conte e Botton (2013), Candido (2010), (1989) e entre outros. Como
conclusão, percebe-se que a narrativa faz o autor e leitor refletirem sobre a
sua relação com o outro e ponderar sobre os rumos da sociedade atual e dos
valores sociais que são por ela estimados.
```

Difference:

```bash
[12/04/25]seed@VM:~/.../Task5$ diff plain.txt plain.ofb.txt
1c1
< A literatura tem a fascinante capacidade de criar situações extremas para for-
---
> A literatura tem a fascinante capacidade de criar sittações extremas para for-
[12/04/25]seed@VM:~/.../Task5$ cmp -l plain.txt plain.ofb.txt | wc -l
1
```




# Breaking a Vigenère Cipher (The “Fat Cats” Challenge)

The goal of this task was to analyze and partially decrypt a text encrypted with a **Vigenère cipher**, using:

- An extended alphabet (A–Z and digits 0–9), with 36 symbols;  
- A secret key of length 5;  
- A hint provided in the assignment: *“Fundamentos de Segurança Informática”*.

The final objective of the challenge was to answer:

> **What should happen to the fat cats?**

---

## Cipher Description

The Vigenère cipher is a polyalphabetic substitution cipher that shifts each plaintext character by an amount determined by a repeating key.  
For an alphabet of size N, encryption and decryption follow:

    C = (B + K) mod N 

    P = (C - K) mod N

In this challenge, the alphabet was defined as:

A–Z → 0–25

0–9 → 26–35


## Provided Ciphertext

N516MHZIFBN5OEDSVKGIY9WD7T4MD9YBP6MJDWDPY0WFOF2MAOXBWDGNX6GPH62D8K3Q4FFA4AOHZIF8T7MFTTCZVMIW66TTCLK9JBP2O1W09JZ3LF90WZ39FXZ2DIBW5DJ9QK9Z7IF8YSS6OMWXGRJ9J27P01KON4MLCJ

## Approach

### 1. Building a Decryption Tool

To analyze the ciphertext efficiently, we developed a Python script to:

- Handle the extended alphabet A–Z + 0–9;  
- Allow *wildcards* (“_”) inside the key for unknown positions;  
- Test candidate key characters one position at a time;  
- Output partial plaintext to evaluate legibility.

```python
alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
ALEN = len(alphabet)

def vigenere_decrypt(ciphertext, key, wildcard="_"):
    plaintext = []
    key = key.upper()

    key_indices = []
    for k in key:
        if k in alphabet:
            key_indices.append(alphabet.index(k))
        else:
            key_indices.append(None)

    for i, char in enumerate(ciphertext):
        k_index = key_indices[i % len(key)]

        if k_index is None:
            plaintext.append(wildcard)
            continue

        if char not in alphabet:
            plaintext.append(char)
            continue

        c_index = alphabet.index(char)
        plaintext.append(alphabet[(c_index - k_index) % ALEN])

    return "".join(plaintext)

```
## Key Recovery Strategy

The key was recovered incrementally starting by the key as "FSI__" which is the acronym of *“Fundamentos de Segurança Informática”*.
After analysing the laintext segment with unknown letters "_":
INT__CHA__ING__NDC__TRO__OME__TTH__EVO__TIO__AKE__STO__IFY__COU__FLI__ASW__CHA__OPE__OUR__DEY__OUD__ETH__WES__ULD__VER__AFR__DTO__ERI__UPA__TAK__HEP__ERB__KIT__IME__E


Observing:

"CHA__ING" -> "CHANGING"

which in the original was 

"HZIFB" 

meaning "NG" was encripted to "FB"

### Reversing "FB" → "NG"

To decrypt a Vigenère cipher we use the formula:

    P = (C - K) mod 36

Since we know from the partially recovered plaintext that:

    Ciphertext: FB
    Plaintext : NG

we can recover the key values by converting each character to its index in the
alphabet (A–Z = 0–25, 0–9 = 26–35) and solving for K.

Character indices:

    F = 5
    B = 1
    N = 13
    G = 6

Key is obtained by:

    K = (C - P) mod 36

**1. F → N**

    K = (5 - 13) mod 36
    K = -8 mod 36
    K = 28   → corresponds to "2"

**2. B → G**

    K = (1 - 6) mod 36
    K = -5 mod 36
    K = 31   → corresponds to "5"

Recovered key segment:

    25


Using that information making the key "FSI25" we got :


INTERCHANGINGMINDCONTROLCOMELETTHEREVOLUTIONTAKEITSTOLLIFYOUCOULDFLICKASWITCHANDOPENYOUR3RDEYEYOUDSEETHATWESHOULDNEVERBEAFRAIDTODIERISEUPANDTAKETHEPOWERBACKITSTIME...


This is a recognizable excerpt from the lyrics of “Uprising” by Muse where there is a very distinct quote:

> **"It's time the fat cats had a heart attack"**


Given that the answer to “What should happen to the fat cats?”, is that the fat cats must have a heart attack.

