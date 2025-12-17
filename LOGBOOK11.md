# Logbook 11 - Public-Key Infrastructure (PKI) Lab

## Task 1: Becoming a Certificate Authority (CA)

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ cp /usr/lib/ssl/openssl.cnf .
[12/17/25]seed@VM:~/.../Crypto_PKI$ ls
```

```bash
Crypto_PKI.tex  Figs  Labsetup  Labsetup-arm  Makefile  openssl.cnf  README.md
[12/17/25]seed@VM:~/.../Crypto_PKI$ mkdir demoCA
[12/17/25]seed@VM:~/.../Crypto_PKI$ mkdir demoCA/{certs,crl,newcerts,serial}
[12/17/25]seed@VM:~/.../Crypto_PKI$ touch demoCA/index.txt
[12/17/25]seed@VM:~/.../Crypto_PKI$ echo "67" > demoCA/index.txt
[12/17/25]seed@VM:~/.../Crypto_PKI$ ls demoCA/
certs  crl  index.txt  newcerts  serial
```

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -keyout ca.key -out ca.crt
Generating a RSA private key
..........................++++
..............................................................................++++
writing new private key to 'ca.key'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:PT
State or Province Name (full name) [Some-State]:Porto
Locality Name (eg, city) []:Porto
Organization Name (eg, company) [Internet Widgits Pty Ltd]:FSI25
Organizational Unit Name (eg, section) []:3LEIC01
Common Name (e.g. server FQDN or YOUR name) []:t01-group04
Email Address []:fsi@up.pt
[12/17/25]seed@VM:~/.../Crypto_PKI$ ls
ca.crt  ca.key  Crypto_PKI.tex  demoCA  Figs  Labsetup  Labsetup-arm  Makefile  openssl.cnf  README.md
```

Setted the pass phrase as "`password`".
