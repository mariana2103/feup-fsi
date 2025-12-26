# Logbook 13 - Sniffing and Spoofing

## Lab Setup

To set up the lab environment, the first step is to start the Dockers containers needed for this lab:

```bash
[12/26/25]seed@VM:~/.../Labsetup$ dcbuild
attacker uses an image, skipping
hostA uses an image, skipping
hostB uses an image, skipping
[12/26/25]seed@VM:~/.../Labsetup$ dcup
WARNING: Found orphan containers (www-10.9.0.80) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Pulling attacker (handsonsecurity/seed-ubuntu:large)...
large: Pulling from handsonsecurity/seed-ubuntu
da7391352a9b: Already exists
14428a6d4bcd: Already exists
2c2d948710f2: Already exists
b5e99359ad22: Pulling fs layer
b5e99359ad22: Pull complete
3d2251ac1552: Pull complete
1059cf087055: Pull complete
b2afee800091: Pull complete
c2ff2446bab7: Pull complete
4c584b5784bd: Pull complete
Digest: sha256:41efab02008f016a7936d9cadfbe8238146d07c1c12b39cd63c3e73a0297c07a
Status: Downloaded newer image for handsonsecurity/seed-ubuntu:large
Creating seed-attacker  ... done
Creating hostA-10.9.0.5 ... done
Creating hostB-10.9.0.6 ... done
Attaching to seed-attacker, hostA-10.9.0.5, hostB-10.9.0.6
hostA-10.9.0.5 |  * Starting internet superserver inetd                  [ OK ] 
hostB-10.9.0.6 |  * Starting internet superserver inetd                  [ OK ] 
```
Then we need to find the name of the corresponding network interface on our vm:

```bash
[12/26/25]seed@VM:~/.../Labsetup$ ifconfig
br-3e94266b6f9e: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.9.0.1  netmask 255.255.255.0  broadcast 10.9.0.255
        inet6 fe80::42:c3ff:feda:2ba7  prefixlen 64  scopeid 0x20<link>
        ether 02:42:c3:da:2b:a7  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 38  bytes 4726 (4.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
The network inteface id is 3e94266b6f9e to find the name we run:

```bash
[12/26/25]seed@VM:~/.../Labsetup$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
ce6cf9138752        bridge              bridge              local
b3581338a28d        host                host                local
3e94266b6f9e        net-10.9.0.0        bridge              local
77acecccbe26        none                null                local
```
Our network interface name is net-10.9.0.0

##  Lab Task Set 1: Using Scapy to Sniff and Spoof Packets

### Set up:

Creating the mycode.py file and inputing the provided code and verifying the output:

```bash 
[12/26/25]seed@VM:~/.../volumes$ nano mycode.py
[12/26/25]seed@VM:~/.../volumes$ ls
mycode.py
[12/26/25]seed@VM:~/.../volumes$ sudo python3 mycode.py 
###[ IP ]### 
  version   = 4
  ihl       = None
  tos       = 0x0
  len       = None
  id        = 1
  flags     = 
  frag      = 0
  ttl       = 64
  proto     = hopopt
  chksum    = None
  src       = 127.0.0.1
  dst       = 127.0.0.1
  \options   \
```

### Task 1.1
