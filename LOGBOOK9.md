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

lowercase.txt

```txt
a casa branca divulgou esta quarta-feira as primeiras imagens da visita de cristiano ronaldo à casa branca, em washington d.c., realizada esta terça-feira.

no vídeo, publicado na rede social instagram, ronaldo e georgina caminham ao lado de donald trump na galeria de retratos presidenciais.
```

plaintext.txt

```txt
a casa branca divulgou esta quartafeira as primeiras imagens da visita de cristiano ronaldo  casa branca em washington dc realizada esta terafeira

no vdeo publicado na rede social instagram ronaldo e georgina caminham ao lado de donald trump na galeria de retratos presidenciais
```