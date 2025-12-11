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

The screenshot demonstrates successful authorization of a privileged action (file retrieval) using a correctly constructed MAC. This confirms that possession of the secret key is sufficient to authorize requests.
