# Logbook 9 - Secret-Key Encryption Lab

## Task 1 - Frequency Analysis

### Step 1 - Generate The Encryption Key

```py
#!/bin/env python3

import random

s = "abcdefghijklmnopqrstuvwxyz"
list = random.sample(s, len(s))
key = ’’.join(list)
print(key)
```

Result:

```bash
[12/03/25]seed@VM:~/.../Files$ python3 key.py
amytbdezwcluqsihfpnjkxovrg
```

### Step 2 - Simplify the Original Article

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
[12/03/25]seed@VM:~/.../Files$ tr -cd ’[a-z][\n][:space:]’ < lowercase.txt > plaintext.txt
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
