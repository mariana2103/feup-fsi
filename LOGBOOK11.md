# Logbook 11 - Public-Key Infrastructure (PKI) Lab

## Lab Setup

To set up the lab environment, the first step is to start the Docker container specifically configured for this lab:

```bash
[12/17/25]seed@VM:~/.../Labsetup$ dcbuild
...
[12/17/25]seed@VM:~/.../Labsetup$ dcup
WARNING: Found orphan containers (mysql-10.9.0.6, elgg-10.9.0.5) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Recreating www-10.9.0.80 ... done
Attaching to www-10.9.0.80
```

After starting the container, it is necessary to configure local DNS resolution so that the custom domain names used in the lab environment correctly point to the web server running in the container. This is achieved by editing the `/etc/hosts` file on the host machine. By adding the following lines, any requests to these domain names will be routed to the server's IP address (10.9.0.80), allowing the browser and command-line tools to resolve and connect to the correct service during the lab:

```txt
10.9.0.80 www.bank32.com
10.9.0.80 www.pedro2025.com
```

## Task 1: Becoming a Certificate Authority (CA)

In this lab, the objective is to simulate the role of a root Certificate Authority (CA). In this context, we will generate a root CA certificate and use it to sign a server certificate for `www.pedro2025.com`, thereby emulating the real-world process of certificate issuance and trust delegation.

The initial step is to prepare the OpenSSL environment by copying the default OpenSSL configuration file (located at `/usr/lib/ssl/openssl.cnf`) into the lab directory.

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ cp /usr/lib/ssl/openssl.cnf .
[12/17/25]seed@VM:~/.../Crypto_PKI$ ls
Crypto_PKI.tex  Figs  Labsetup  Labsetup-arm  Makefile  openssl.cnf  README.md
```

The following part of the `openssl.cnf` file defines the parameters and directory structure required for certificate management that need to be created:

```txt
[ CA_default ]
dir = ./demoCA # Where everything is kept
certs = $dir/certs # Where the issued certs are kept
crl_dir = $dir/crl # Where the issued crl are kept
database = $dir/index.txt # database index file.
#unique_subject = no # Set to ’no’ to allow creation of
# several certs with same subject.
new_certs_dir = $dir/newcerts # default place for new certs.
serial = $dir/serial # The current serial number
```

The following commands will create the necessary folders and initialize the required files as specified in the configuration section above:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ mkdir demoCA
[12/17/25]seed@VM:~/.../Crypto_PKI$ mkdir demoCA/{certs,crl,newcerts,serial}
[12/17/25]seed@VM:~/.../Crypto_PKI$ touch demoCA/index.txt
[12/17/25]seed@VM:~/.../Crypto_PKI$ echo "67" > demoCA/index.txt
[12/17/25]seed@VM:~/.../Crypto_PKI$ ls demoCA/
certs  crl  index.txt  newcerts  serial
```

After this, we need to run the following command to become a CA:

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

During the key generation process, the pass phrase was set to "password" to protect the private key file (`ca.key`).

Executing this command creates the 2 following files:

- `ca.key`: Contains the private key for the root CA, encrypted with the chosen pass phrase. It must be kept secure, as it is used to sign certificates and represents the trust anchor for the CA.
- `ca.crt`: Contains the self-signed root CA certificate, which includes the public key and identifying information. This certificate will be used to sign and validate other certificates within the PKI hierarchy.

### Questions

#### What part of the certificate indicates this is a CA’s certificate?

This is indicated in `ca.crt` by the `CA:TRUE` value under the Basic Constraints extension.

```txt
X509v3 extensions:
    X509v3 Subject Key Identifier:
        B2:06:5E:6B:D6:71:AB:04:2C:87:6D:90:66:8C:EB:AB:9E:7C:39:48
    X509v3 Authority Key Identifier:
        keyid:B2:06:5E:6B:D6:71:AB:04:2C:87:6D:90:66:8C:EB:AB:9E:7C:39:48

    X509v3 Basic Constraints: critical
        CA:TRUE
```

#### What part of the certificate indicates this is a self-signed certificate?

This is shown in `ca.crt` by the Issuer and Subject fields being identical, confirming it is self-signed.

```txt
Issuer: C = PT, ST = Porto, L = Porto, O = FSI25, OU = 3LEIC01, CN = t01-group04, emailAddress = fsi@up.pt
Validity
    Not Before: Dec 17 12:10:39 2025 GMT
    Not After : Dec 15 12:10:39 2035 GMT
Subject: C = PT, ST = Porto, L = Porto, O = FSI25, OU = 3LEIC01, CN = t01-group04, emailAddress = fsi@up.pt
```

#### In the RSA algorithm, we have a public exponent e, a private exponent d, a modulus n, and two secret numbers p and q, such that n = pq. Please identify the values for these elements in your certificate and key files

- Public exponent (`publicExponent`) (`ca.crt`): 65537 (0x10001)
- Private exponent (`privateExponent`) (`ca.key`):

```txt
4c:9e:fc:6f:9d:21:ab:ec:fd:4c:91:f1:95:98:59:
da:50:44:22:58:15:ea:63:f1:0e:0e:cd:3b:7b:aa:
47:7d:87:45:f4:a9:e2:52:b8:78:3f:14:50:50:44:
a9:33:d3:dc:5d:de:65:04:33:60:9f:a4:da:e2:ec:
a5:b7:f3:13:c8:7c:c6:47:d7:8a:e9:45:fe:53:a6:
a9:c8:57:90:e1:ca:15:7c:f8:b8:a1:8c:7d:f8:eb:
41:18:3e:7e:a2:30:b4:62:f9:0b:81:fb:dc:2a:54:
99:91:b9:10:5c:71:a4:25:f9:0f:e2:05:fb:d0:75:
2b:84:b3:73:51:cd:b3:ff:b6:ac:a9:47:eb:dd:1b:
cb:40:ef:f3:a0:ad:4e:fe:03:27:61:e0:c7:c6:1d:
09:4c:37:78:03:37:8c:e3:75:77:b2:11:65:40:32:
33:26:03:b1:9b:c7:60:65:2e:16:5a:b5:b9:b9:ee:
10:40:31:88:ac:24:18:cf:4b:5b:f3:d3:20:6f:46:
1a:e8:5f:d4:c2:fd:e9:82:46:56:66:a8:3c:4a:68:
e7:ca:a1:a1:f3:ae:2e:49:af:dc:f6:f4:25:d6:9b:
a1:c7:39:c2:89:d5:62:98:4b:b9:c1:12:d3:2d:a8:
66:40:46:24:ea:b3:3a:1d:02:ac:b4:f9:6c:e0:13:
1b:cb:0d:f8:98:55:50:c4:3b:2b:af:d3:d1:c6:a8:
2a:87:45:7b:6e:3c:ac:4a:0b:e6:9b:ef:4f:da:b6:
4d:2c:e0:5a:44:0a:02:e3:f3:84:b8:8c:9a:75:21:
da:32:a4:41:d3:40:ba:05:32:f4:15:55:c4:10:89:
07:86:0d:79:ce:70:25:e1:7c:a8:23:63:d2:95:8a:
28:87:b8:8a:03:54:34:27:d4:73:3c:ee:25:4c:59:
76:9e:33:fe:c3:77:29:9f:d6:eb:40:dc:60:67:4b:
3f:3e:a1:94:19:3d:0c:21:27:47:76:89:8c:74:6a:
a0:98:4d:3c:b5:a2:0f:30:59:0b:d9:15:7a:ba:90:
af:6e:ce:3b:21:f9:61:ce:27:d2:72:25:26:49:79:
de:b0:05:37:dc:4f:db:a6:d3:33:c5:df:6f:37:63:
70:fe:09:01:18:14:0b:2e:4b:48:ae:f5:d5:b5:87:
7f:27:99:eb:1d:06:1a:01:41:0a:2e:33:86:da:2d:
47:8d:c7:f1:77:6c:66:66:58:f2:ef:9f:07:74:1d:
7d:bc:d7:b5:a3:6e:53:8d:3f:83:0e:48:15:0c:a1:
ad:13:5b:15:24:96:a9:f0:10:3b:e3:a1:12:18:51:
89:20:bd:25:7c:49:3f:27:80:57:61:1e:03:52:2e:
8d:e1
```

- Modulus (`modulus`) (`ca.key`):

```txt
00:d4:25:8f:fb:15:cb:cb:77:4e:8e:e2:74:3d:1b:
2f:13:61:e7:d8:54:e1:c3:ee:0a:5c:72:c3:de:9c:
a0:30:30:f5:6a:bf:41:e5:e0:67:f2:3c:eb:13:95:
06:5a:8d:37:92:4e:b8:f9:63:2e:68:29:c3:6b:01:
45:6b:88:6f:0c:a6:37:7d:bf:0a:7a:38:fc:35:d5:
c9:97:af:8c:54:fa:f2:e7:d4:06:e5:5a:94:82:f7:
c5:9e:65:87:c3:9d:45:23:5c:e0:56:78:21:60:bc:
1b:fd:36:8f:42:eb:94:a1:9e:ef:2b:72:40:90:e8:
c1:f0:ec:06:0e:8c:a7:7c:1c:68:91:2f:66:37:bb:
62:2f:98:77:73:7e:4f:e6:82:f9:ce:9b:44:6f:9a:
4d:0a:d9:be:54:dd:68:5e:9a:2a:8f:68:29:f4:cf:
fe:d3:29:69:0e:77:1c:0e:95:cc:57:39:4c:fd:13:
7c:ae:7f:82:cf:80:15:82:e1:91:3e:0c:c0:8f:4e:
df:1f:8a:f6:c6:a4:e6:06:e1:6f:1f:df:73:dd:55:
37:6b:90:92:e1:0f:82:bc:67:07:67:9e:c2:99:4e:
2a:f6:7d:e2:d1:4b:78:08:a0:91:8d:cc:5a:1d:cf:
f9:a3:bb:00:8d:bb:dd:5b:38:2f:00:25:ca:55:1c:
92:f7:0e:21:da:37:e8:b8:1d:f6:ab:81:a8:0d:5f:
75:d4:18:cb:39:a4:3a:9f:39:18:e6:98:23:dd:32:
7b:dc:aa:0e:9a:9e:98:b2:81:1f:2d:bb:db:ed:36:
45:a5:8f:2a:7d:a4:f4:63:8c:de:25:7f:7b:9c:42:
93:29:17:f9:31:7a:3f:48:e1:1b:a6:18:90:8f:78:
9d:f8:0e:50:3f:c3:ae:04:b4:68:f3:af:1b:bd:6a:
e4:8c:5c:86:ea:e1:c7:29:77:90:30:74:16:d8:79:
2d:da:1c:86:d3:71:f2:ab:d1:17:68:8a:7d:57:93:
e1:ef:be:f1:4a:7b:b3:43:a8:c3:f1:90:42:3c:84:
14:f0:17:a2:c3:e2:f8:85:3d:1c:10:89:f1:50:86:
ad:f4:a8:eb:4f:b4:b8:2e:1f:70:c9:64:37:39:07:
bd:b7:ba:44:bd:6e:ef:5c:c7:c4:51:76:15:d5:5a:
e4:ac:a7:8f:3a:61:60:f1:b6:a5:57:c9:14:32:71:
57:c5:02:20:2c:fa:86:df:3a:6f:ad:34:8f:97:ce:
a6:76:88:7c:55:58:33:8a:77:d6:d3:b8:b6:a6:b2:
b0:6d:64:e5:0b:b7:d4:9e:80:cf:f1:5e:9e:f9:13:
af:6d:2a:95:00:b1:9d:f1:5f:6f:90:e9:bb:f5:5b:
fa:b3:a3
```

- p (`prime1`) (`ca.key`):

```txt
00:fa:c7:55:94:44:8d:3c:58:05:df:9f:64:91:2b:
0d:6f:e7:b5:28:35:98:f1:45:0d:80:af:77:25:2b:
3f:1b:76:5c:eb:26:70:7d:1a:2c:3d:3c:44:39:1d:
5c:75:d4:33:52:94:2b:f5:b8:61:71:03:e7:03:65:
29:9d:64:4c:2e:26:4e:a3:b4:ce:74:13:40:13:c0:
f1:47:c5:16:35:75:c8:b4:93:32:c2:49:c1:3b:d3:
6a:6b:0e:79:fa:17:c8:32:3d:cb:ee:48:81:59:e7:
d8:3f:c0:6f:5b:2f:09:23:53:04:49:d9:2d:70:67:
80:91:05:e4:ce:d9:9f:cc:a9:a2:03:4c:79:47:39:
27:58:ac:2d:bd:89:02:99:40:30:8a:11:78:de:2e:
44:18:46:42:8f:bd:45:81:c3:55:86:59:3e:9b:fa:
f3:ff:38:08:cd:ca:c9:ad:84:dc:e4:11:75:5f:f9:
9d:b1:7c:e0:a4:73:38:29:c3:0e:5c:85:d9:26:e0:
d1:0c:e0:90:7b:31:79:95:21:ae:72:ed:87:79:77:
39:04:7e:fe:26:19:ec:af:dc:52:ac:42:18:22:4a:
16:e7:39:dd:c7:84:f9:cf:a5:a1:d9:c4:fd:db:ee:
25:cb:cf:3a:5e:40:83:34:cc:71:2e:f0:48:14:5d:
63:c9
```

- q (`prime2`) (`ca.key`):

```txt
00:d8:90:51:4e:5f:b1:bb:7c:41:46:ee:30:09:42:
16:d9:dc:54:19:78:02:08:7d:99:5e:83:37:ce:21:
39:43:9b:20:8f:62:85:b2:e0:cf:70:b8:ef:82:0d:
aa:52:e9:c9:0f:ca:58:72:c6:93:9f:43:f9:45:b3:
49:3a:5e:e8:27:48:52:e2:fa:b6:d9:8c:d7:5f:30:
27:17:dd:1a:3e:0d:c1:d4:17:4e:0d:03:73:c0:d9:
98:91:e6:2f:5e:a2:26:db:5e:57:b8:3b:37:43:7c:
b4:a4:54:d7:de:99:2e:5e:37:33:74:9b:e9:9d:4a:
7d:56:64:79:a7:11:01:84:3c:71:24:4b:ca:49:f3:
93:f8:ef:f2:50:0a:e8:76:07:00:0e:80:4b:70:dc:
df:8c:57:5a:de:6c:72:ea:64:81:d9:a2:d3:f3:da:
ba:32:79:1b:52:11:f5:63:97:bd:d4:c3:95:64:b3:
80:d5:d4:8b:32:85:9a:d7:74:9a:76:08:92:a3:20:
b1:42:47:f2:82:15:06:9d:1d:18:83:2f:79:5b:fc:
ed:c2:66:7b:85:e5:e2:f5:ff:4d:86:c3:d1:b8:47:
6e:40:7e:c4:1f:e6:9e:cc:f5:7d:23:c3:24:68:cb:
c1:0a:4d:2e:4a:08:c0:81:ba:63:9c:e3:08:89:ad:
1a:0b
```

## Task 2: Generating a Certificate Request for Your Web Server

With the root CA setted up, the next step is to issue a certificate for the web server. This process begins by generating a Certificate Signing Request (CSR) along with a new public/private key pair for the server. The CSR contains the server's public key and identifying information, and will be submitted to the CA for signing. The private key remains securely stored on the server and is never shared.

To generate the CSR, we need to run the following command:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl req -newkey rsa:2048 -sha256 -keyout server.key -out server.csr -subj "/CN=www.pedro2025.com/O=Pedro 2025 Inc./C=PT" -passout pass:password
Generating a RSA private key
........................+++++
...............................................................+++++
writing new private key to 'server.key'
-----
```

This command generates two important files:

- `server.csr`: The Certificate Signing Request file, which contains the server's public key and identifying information. This file is intended to be sent to the CA for signing.
- `server.key`: The server's private key, encrypted with the specified pass phrase. This key must remain confidential and is used to establish secure communications on the server.

The next step is to include additional domain names in the CSR. This ensures that the resulting certificate will be valid for multiple hostnames. To accomplish this, use a similar command as before, but add the `-addext` flag to specify the SANs directly:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl req -newkey rsa:2048 -sha256 -keyout server.key -out server.csr -subj "/CN=www.pedro2025.com/O=Pedro 2025 Inc./C=PT" -passout pass:dees -addext "subjectAltName = DNS:www.pedro2025.com, DNS:www.pedro2025A.com, DNS:www.pedro2025B.com"
Generating a RSA private key
.................................................................+++++
................+++++
writing new private key to 'server.key'
-----

```

We can ensure that the changes were correctly applied by inspecting the key using the following command:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl req -in server.csr -text -noout
```

In the attributes section, we have verified that it was correctly configured:

```txt
Attributes:
        Requested Extensions:
            X509v3 Subject Alternative Name:
                DNS:www.pedro2025.com, DNS:www.pedro2025A.com, DNS:www.pedro2025B.com
```

## Task 3: Generating a Certificate for your server

After generating the Certificate Signing Request (CSR) for the web server, the next step is for the Certificate Authority (CA) to verify and sign this request, issuing a valid server certificate.

First, the copy_extensions option was uncommented in openssl.cnf to ensure that the extensions defined in the CSR (such as SANs) are included in the issued certificate.

```bash
# Extension copying option: use with caution.
copy_extensions = copy
```

The following command is used to sign the CSR using the CA’s private key and certificate:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl ca -config openssl.cnf -policy policy_anything \
-md sha256 -days 3650 \
-in server.csr -out server.crt -batch \
-cert ca.crt -keyfile ca.key
```

During execution, OpenSSL prompts for the CA private key pass phrase and asks for confirmation to sign the certificate:

```txt
Sign the certificate? [y/n]:y
1 out of 1 certificate requests certified, commit? [y/n]y
```

This command produces the following file:

* `server.crt`: The signed server certificate, issued by the CA. This certificate binds the server’s public key to its identity and is trusted by any client that trusts the CA certificate (`ca.crt`).

To verify the contents of the issued certificate, the following command is used:

```bash
[12/17/25]seed@VM:~/.../Crypto_PKI$ openssl x509 -in server.crt -text -noout
```

From the certificate output, it can be verified that the Issuer corresponds to the CA, the Subject matches www.pedro2025.com, the requested Subject Alternative Names are present, and the certificate is not a CA certificate, as indicated by CA:FALSE in the Basic Constraints.


```txt
X509v3 Basic Constraints:
    CA:FALSE
```

This confirms that the certificate is valid for server authentication and cannot be used to issue other certificates.

## Task 4: Deploying Certificate in an Apache-Based HTTPS Website



With the server certificate successfully signed by our Certificate Authority (CA), the final task is to deploy this certificate on an Apache web server and validate secure HTTPS communication. This task demonstrates how public-key certificates are used in practice to protect web traffic using TLS.

The Apache web server is already installed inside the provided Docker container and supports HTTPS. An example HTTPS website (`bank32.com`) is included in the lab setup and was used as a reference to configure our own secure website (`www.pedro2025.com`). Apache allows hosting multiple websites simultaneously using VirtualHost configuration files located in `/etc/apache2/sites-available`.

Based on the provided example, a new VirtualHost configuration file named `pedro2025_apache_ssl.conf` was created. This configuration specifies the domain name, alternative aliases, document root, and the certificate files required for HTTPS connections. The configuration used is shown below:

```txt
<VirtualHost *:443>
    DocumentRoot /var/www/bank32
    ServerName www.pedro2025.com
    ServerAlias www.pedro2025A.com
    ServerAlias www.pedro2025B.com
    DirectoryIndex index.html

    SSLEngine On
    SSLCertificateFile /certs/server.crt
    SSLCertificateKeyFile /certs/server.key
</VirtualHost>
```

The server certificate (`server.crt`) and the corresponding private key (`server.key`) were copied from the virtual machine into the container’s `/certs` directory, ensuring that Apache could access them. Before launching the HTTPS service, Apache’s SSL module was enabled and the new website configuration was activated using `a2enmod ssl` and `a2ensite pedro2025_apache_ssl`.

The Apache server was then started manually using `service apache2 start`. During startup, Apache prompted for the pass phrase of the encrypted private key. The password used in this lab was `password`, which allowed Apache to successfully load the key and initialize the TLS configuration.

After the server was running, the website was accessed through the browser using `https://www.pedro2025.com`. At this point, the browser displayed a security warning indicating a potential risk. This behavior was expected, as the server certificate was signed by a custom Certificate Authority that is not trusted by browsers by default. Although the connection was encrypted, the browser could not verify the certificate trust chain.

To resolve this issue, the CA certificate (`ca.crt`) was manually imported into Firefox’s trusted authorities store by navigating to `about:preferences#privacy`, opening the Certificate Manager, and importing the certificate under the Authorities tab with the option to trust it for identifying websites enabled. Once the CA certificate was installed, Firefox trusted all certificates issued by this CA.

After refreshing the page, the website loaded successfully over HTTPS without any security warnings. The browser confirmed a secure connection, indicating that the certificate chain was valid and trusted. This demonstrated that the server certificate was correctly signed, the CA was properly trusted by the client, and encrypted communication between the browser and the web server was successfully established.

![Result](/assets/logbook11/task4.png "Task 4")

With this final verification, the PKI lab was completed, covering certificate creation, certificate signing, HTTPS deployment, browser trust configuration, and secure web communication using TLS.

## Task 5: Launching a Man-In-The-Middle Attack

Like in the previous task we need to launch an HTTPS website in this case we choose to impersonate facebook. To do that we follow the exact same steps and don't forget to add a new entry to the /etc/hosts directory for dns conflit resolution.
```txt
<VirtualHost *:443>
    DocumentRoot /var/www/bank32
    ServerName www.facebook3.com
    ServerAlias www.facebookA.com
    ServerAlias www.facebookB.com
    DirectoryIndex index.html
    SSLEngine On
    SSLCertificateFile /certs/face.crt
    SSLCertificateKeyFile /certs/face.key
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot /var/www/bank32
    ServerName www.facebook3.com
    DirectoryIndex index_red.html
</VirtualHost>
```
```bash
[12/19/25]seed@VM:~/.../Labsetup$ docker cp server.key 94:/certs/face.key
[12/19/25]seed@VM:~/.../Labsetup$ docker cp server.crt 94:/certs/face.crt
```
```txt
10.9.0.80 www.facebook3.com
```

![Result](/assets/logbook11/task5.png "Task 5")

## Task 6: Launching a Man-In-The-Middle Attack with a Compromised CA

In the previous task, the attack failed because the certificate was issued for the domain www.pedro2025.com. 
As a result, the browser detected a mismatch between the requested domain and the certificate’s Common Name / SAN, and rejected the connection.
In this task, our goal is to demonstrate that a Man-In-The-Middle attack becomes possible when the Certificate Authority itself is compromised.


Creating a new Key and certificate for the server
```bash
[12/19/25]seed@VM:~/.../Labsetup$ openssl req -newkey rsa:2048 -sha256 \
> -keyout server1.key -out server1.csr \
> -subj "/CN=www.facebook3.com/O=facebook3 Inc./C=US" \
> -passout pass:password
Generating a RSA private key
........+++++
.................................................+++++
writing new private key to 'server1.key'
-----
```
Create a certificate for the given domain using the compromised CA
```bash
[12/19/25]seed@VM:~/.../Labsetup$ openssl ca -config openssl.cnf -policy policy_anything -md sha256 -days 3650 -in server1.csr -out server1.crt -batch -cert ca.crt -keyfile ca.key
Using configuration from openssl.cnf
Enter pass phrase for ca.key:
Check that the request matches the signature
Signature ok
Certificate Details:
        Serial Number: 67 (0x43)
        Validity
            Not Before: Dec 19 17:22:01 2025 GMT
            Not After : Dec 17 17:22:01 2035 GMT
        Subject:
            countryName               = US
            organizationName          = facebook3 Inc.
            commonName                = www.facebook3.com
        X509v3 extensions:
            X509v3 Basic Constraints: 
                CA:FALSE
            Netscape Comment: 
                OpenSSL Generated Certificate
            X509v3 Subject Key Identifier: 
                4E:C0:04:04:C4:72:79:95:0D:A0:7B:1F:86:2E:79:F1:CC:6B:6F:CA
            X509v3 Authority Key Identifier: 
                keyid:5F:68:4F:69:9C:A1:04:67:18:24:73:64:FF:13:F2:C7:B9:92:AC:DE

Certificate is to be certified until Dec 17 17:22:01 2035 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated
```
After creating the certificate and the key, we can copy them into the container:
```bash
[12/19/25]seed@VM:~/.../Labsetup$ docker cp server1.key 94:/certs/face.key
[12/19/25]seed@VM:~/.../Labsetup$ docker cp server1.crt 94:/certs/face.crt
```

Restart the apache to use the newly created files instead of the old ones
```bash
root@94ab0626111b:~# service apache2 restart
```
![Result](/assets/logbook11/Task6.png "Task 6")

We demonstrate that a Man-In-The-Middle attack becomes possible when a Certificate Authority is compromised. Since the attacker controls a trusted CA, they can generate a new server key and issue a certificate whose Common Name or Subject Alternative Name matches the target website. Because the browser trusts the compromised CA, it accepts the certificate, allowing the attacker to successfully impersonate the website over HTTPS.

