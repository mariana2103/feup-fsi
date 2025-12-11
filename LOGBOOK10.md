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

### Sending a Download Command

To send a download command to the server, we first need to attach a `&download=...` string to the request and regenerate the MAC hash, like so:

New key:

```txt
Key:R = xciujk:myname=PedroCastro&uid=1005&lstcmd=1&download=secret.txt
```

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
