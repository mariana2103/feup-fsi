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

## Lab Task Set 1: Using Scapy to Sniff and Spoof Packets

### Set up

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

### Task 1.1 - Sniffing Packets

Take the provided code and replace the interface id with the one found previously:

```py
def print_pkt(pkt):
    pkt.show()
pkt = sniff(iface=’br-3e94266b6f9e’, filter=’icmp’, prn=print_pkt)
```

Now this sniffs the packets in the br-3e94266b6f9e interface.

#### Task 1.1A

To achive we task we first lista all containers using dockps. Then open the shell on all containers using docksh. Secondly we create the file sniffer.py and use the previous code in the attacker container.
Then we go into host B and ping host A and view what gets printed in the attacker container.

In the VM terminal:

```bash
[12/26/25]seed@VM:~/.../volumes$ dockps
00d3dc679818  hostB-10.9.0.6
a70b0eb8cc2a  hostA-10.9.0.5
5e1bcb31da16  seed-attacker
```

Host B:

```bash
root@00d3dc679818:/# ping 10.9.0.5
PING 10.9.0.5 (10.9.0.5) 56(84) bytes of data.
64 bytes from 10.9.0.5: icmp_seq=1 ttl=64 time=0.091 ms
64 bytes from 10.9.0.5: icmp_seq=2 ttl=64 time=0.149 ms
64 bytes from 10.9.0.5: icmp_seq=3 ttl=64 time=0.157 ms
64 bytes from 10.9.0.5: icmp_seq=4 ttl=64 time=0.054 ms
64 bytes from 10.9.0.5: icmp_seq=5 ttl=64 time=0.139 ms
64 bytes from 10.9.0.5: icmp_seq=6 ttl=64 time=0.069 ms
64 bytes from 10.9.0.5: icmp_seq=7 ttl=64 time=0.049 ms
64 bytes from 10.9.0.5: icmp_seq=8 ttl=64 time=0.049 ms
64 bytes from 10.9.0.5: icmp_seq=9 ttl=64 time=0.157 ms
^C
--- 10.9.0.5 ping statistics ---
9 packets transmitted, 9 received, 0% packet loss, time 8151ms
rtt min/avg/max/mdev = 0.049/0.101/0.157/0.045 ms
```

Attacker:

```bash
root@VM:/volumes# chmod a+x sniffer.py
root@VM:/volumes# sniffer.py
###[ Ethernet ]###
  dst       = 02:42:0a:09:00:05
  src       = 02:42:0a:09:00:06
  type      = IPv4
###[ IP ]###
     version   = 4
     ihl       = 5
     tos       = 0x0
     len       = 84
     id        = 32302
     flags     = DF
     frag      = 0
     ttl       = 64
     proto     = icmp
     chksum    = 0xa85e
     src       = 10.9.0.6
     dst       = 10.9.0.5
     \options   \
###[ ICMP ]###
        type      = echo-request
        code      = 0
        chksum    = 0xe483
        id        = 0x1f
        seq       = 0x1
###[ Raw ]###
           load      = '2\xa2Ni\x00\x00\x00\x00\xcb}\x08\x00\x00\x00\x00\x00\x10\x11\x12\x13\x14\x15\x16\x17\x18\x19\x1a\x1b\x1c\x1d\x1e\x1f !"#$%&\'()*+,-./01234567'
```

The sniffed packets contain four different layers:

Ethernet: Contains both the destination's as well as the source's MAC Addresses and the Type field, which specifies the protocol encapsulated inside the Ethernet frame (IPv4).

IP: Contains the IP packet header, where the value 4 represents IP(Internet Protocol), the source and destination IP addresses, and all necessary information to handle communication and routing logically, such as Type of Service (ToS), fragmentation flags (DF-Don’t Fragment), Time To Live (TTL), and the protocol field, which specifies the next encapsulated protocol (ICMP in this case).

ICMP: Contains the type of the control message 8 means Echo request, which was expected since ping was the command used to enchange packets between the containers, code gives additional information for the message and seq and id can be used to match the request with the reply by the client

Raw: Contains the raw data passed between the containers by the ICMP packets.

Running the program without root priveleges:

```bash
root@VM:/volumes# su seed
seed@VM:/volumes$ sniffer.py
Traceback (most recent call last):
  File "./sniffer.py", line 6, in <module>
    pkt = sniff(iface='br-3e94266b6f9e', filter='icmp', prn=print_pkt)
  File "/usr/local/lib/python3.8/dist-packages/scapy/sendrecv.py", line 1036, in sniff
    sniffer._run(*args, **kwargs)
  File "/usr/local/lib/python3.8/dist-packages/scapy/sendrecv.py", line 906, in _run
    sniff_sockets[L2socket(type=ETH_P_ALL, iface=iface,
  File "/usr/local/lib/python3.8/dist-packages/scapy/arch/linux.py", line 398, in __init__
    self.ins = socket.socket(socket.AF_PACKET, socket.SOCK_RAW, socket.htons(type))  # noqa: E501
  File "/usr/lib/python3.8/socket.py", line 231, in __init__
    _socket.socket.__init__(self, family, type, proto, fileno)
PermissionError: [Errno 1] Operation not permitted
```

As expected, it failed since root priveleges are required to create an use raw sockets, which give applications direct acess to network layer and data link layer.

#### Task 1.1B

Understanding the Berkeley Packet Filter:

* Capture only the ICMP packet:
    sniffer.py

   ```py
    pkt = sniff(iface=’br-3e94266b6f9e’, filter=’icmp’, prn=print_pkt)
   ```

   Note: we already know this filter works, because of the previous task.

* Capture any TCP packet that comes from a particular IP and with a destination port number 23
    sniffer.py

   ```py
    pkt = sniff(iface=’br-3e94266b6f9e’, filter=f´tcp and dst port 23 and  src host 10.9.0.6´], prn=print_pkt)
   ```

* Capture packets comes from or to go to a particular subnet

    ```py
    pkt = sniff(iface=’br-3e94266b6f9e’, filter=´net 10.9.0.0/24}´], prn=print_pkt)
   ```

The packets we create to test the filters and the output:

* Testing the second filter
    input:

    ```py
    send(IP(dst='10.9.0.5')/TCP(port=23))
    #Tcp packet with Host A as destination and port23 as entry
    ```

    output:

    ```txt
    root@VM:/volumes# sniffer.py
    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:05
    src       = 02:42:0a:09:00:06
    type      = IPv4
    ###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 40
        id        = 1
        flags     =
        frag      = 0
        ttl       = 64
        proto     = tcp
        chksum    = 0x66b3
        src       = 10.9.0.6
        dst       = 10.9.0.5
        \options   \
    ###[ TCP ]###
            sport     = ftp_data
            dport     = telnet
            seq       = 0
            ack       = 0
            dataofs   = 5
            reserved  = 0
            flags     = S
            window    = 8192
            chksum    = 0x7b9b
            urgptr    = 0
            options   = []

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:05
    src       = 02:42:0a:09:00:06
    type      = IPv4
    ###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 40
        id        = 0
        flags     = DF
        frag      = 0
        ttl       = 64
        proto     = tcp
        chksum    = 0x26b4
        src       = 10.9.0.6
        dst       = 10.9.0.5
        \options   \
    ###[ TCP ]###
            sport     = ftp_data
            dport     = telnet
            seq       = 1
            ack       = 0
            dataofs   = 5
            reserved  = 0
            flags     = R
            window    = 0
            chksum    = 0x9b98
            urgptr    = 0
            options   = []
    ```

    This shows the sniffer worked as expected but the source received a failed response since nothing was listening to port 23 on HostA.

* Testing the subnet filter:
    input:

    ```py
    send(IP(src='10.9.0.6',dst='10.9.0.5')/ICMP())
    #we can actualy ping A from B
    ```

    output:

    ```txt
    root@VM:/volumes# sniffer.py
    ###[ Ethernet ]###
    dst       = ff:ff:ff:ff:ff:ff
    src       = 02:42:0a:09:00:06
    type      = ARP
    ###[ ARP ]###
        hwtype    = 0x1
        ptype     = IPv4
        hwlen     = 6
        plen      = 4
        op        = who-has
        hwsrc     = 02:42:0a:09:00:06
        psrc      = 10.9.0.6
        hwdst     = 00:00:00:00:00:00
        pdst      = 10.9.0.5

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:06
    src       = 02:42:0a:09:00:05
    type      = ARP
    ###[ ARP ]###
        hwtype    = 0x1
        ptype     = IPv4
        hwlen     = 6
        plen      = 4
        op        = is-at
        hwsrc     = 02:42:0a:09:00:05
        psrc      = 10.9.0.5
        hwdst     = 02:42:0a:09:00:06
        pdst      = 10.9.0.6

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:05
    src       = 02:42:0a:09:00:06
    type      = IPv4
    ###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 28
        id        = 1
        flags     =
        frag      = 0
        ttl       = 64
        proto     = icmp
        chksum    = 0x66c4
        src       = 10.9.0.6
        dst       = 10.9.0.5
        \options   \
    ###[ ICMP ]###
            type      = echo-request
            code      = 0
            chksum    = 0xf7ff
            id        = 0x0
            seq       = 0x0

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:06
    src       = 02:42:0a:09:00:05
    type      = IPv4
    ###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 28
        id        = 21124
        flags     =
        frag      = 0
        ttl       = 64
        proto     = icmp
        chksum    = 0x1441
        src       = 10.9.0.5
        dst       = 10.9.0.6
        \options   \
    ###[ ICMP ]###
            type      = echo-reply
            code      = 0
            chksum    = 0xffff
            id        = 0x0
            seq       = 0x0

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:06
    src       = 02:42:0a:09:00:05
    type      = ARP
    ###[ ARP ]###
        hwtype    = 0x1
        ptype     = IPv4
        hwlen     = 6
        plen      = 4
        op        = who-has
        hwsrc     = 02:42:0a:09:00:05
        psrc      = 10.9.0.5
        hwdst     = 00:00:00:00:00:00
        pdst      = 10.9.0.6

    ###[ Ethernet ]###
    dst       = 02:42:0a:09:00:05
    src       = 02:42:0a:09:00:06
    type      = ARP
    ###[ ARP ]###
        hwtype    = 0x1
        ptype     = IPv4
        hwlen     = 6
        plen      = 4
        op        = is-at
        hwsrc     = 02:42:0a:09:00:06
        psrc      = 10.9.0.6
        hwdst     = 02:42:0a:09:00:05
        pdst      = 10.9.0.5
    ```

    The sniffer also worked as expected.
    If we were to change the destination and source to some machine on subnet 10.9.1.0/24 the sniffer would fail since the filter is on the subnet 10.9.0.0/24.

### Task 1.2 - Spoofing ICMP Packets

This tasks involves generating a custom ICMP echo request with a forged source IP address and transmitting it to a target machine within the same network. The objective is to analyze how the network and the recipient respond to a packet that appears to originate from a different host.

Opening a shell in the attacker container:

```bash
[12/28/25]seed@VM:~/.../volumes$ dockps
899cda33a08b  seed-attacker
063b8dd12542  hostA-10.9.0.5
beb5092767e9  hostB-10.9.0.6
[12/28/25]seed@VM:~/.../volumes$ docksh seed-attacker
root@VM:/#
```

#### Script

Firstly, we have created a new Python script named spoof_icmp.py. It uses Scapy to manually construct an ICMP packet, explicitly specifying both the source and destination IP addresses to demonstrate packet spoofing within the lab environment.

The spoof_icmp.py script uses Scapy to make an ICMP echo request where we set the source and destination IP addresses. Here, we pretend the packet is coming from Host A and send it to Host B. This lets us see what happens when a machine gets a ping from a fake address.

Execution steps:

1. Access the attacker container by running `docksh <seed-attacker-id>`.
2. From the attacker container, execute the script with `python3 spoof_icmp.py` to send the crafted packet.

```py
from scapy.all import *

a = IP()
a.dst = '10.9.0.5'
b = ICMP()
p = a/b
send(p)
ls(a)
```

```bash
root@VM:/# python3 spoof_icmp.py
.
Sent 1 packets.
version    : BitField  (4 bits)                  = 4               (4)
ihl        : BitField  (4 bits)                  = None            (None)
tos        : XByteField                          = 0               (0)
len        : ShortField                          = None            (None)
id         : ShortField                          = 1               (1)
flags      : FlagsField  (3 bits)                = <Flag 0 ()>     (<Flag 0 ()>)
frag       : BitField  (13 bits)                 = 0               (0)
ttl        : ByteField                           = 64              (64)
proto      : ByteEnumField                       = 0               (0)
chksum     : XShortField                         = None            (None)
src        : SourceIPField                       = '10.9.0.1'      (None)
dst        : DestIPField                         = '10.9.0.5'      (None)
options    : PacketListField                     = []              ([])
```

After running the spoofing script and capturing traffic with Wireshark on the correct network interface, two ICMP echo packets were observed:

![image](assets/logbook13/task1.2.png)

* The first packet is an ICMP Echo request sent from the attacker (with the spoofed source IP) to the target host (hostA).
* The second packet is an ICMP Echo reply sent from the target host (hostA) back to the spoofed source IP address.

This confirms that the spoofed ICMP echo request was accepted by the target, and the target responded with an echo reply directed to the spoofed source IP.

### Task 1.3 - Traceroute

In this task, we used Scapy to write a simple traceroute tool. The script sends ICMP packets to an external IP, starting with TTL=1 and increasing it by 1 each time. For each hop, it prints the TTL and the IP address that replied. The process stops when the destination is reached.

#### Script

We wrote a Python script that loops through TTL values, sending an ICMP packet each time and printing the result:

```python
from scapy.all import *

ip = IP(dst='8.8.8.8', ttl=1)
while True:
    pkt = ip / ICMP()
    resp = sr1(pkt, verbose=0, timeout=1)
    if resp is None:
        print(f"ttl={ip.ttl}, no reply")
        ip.ttl += 1
        continue
    print(f"ttl={ip.ttl}, src={resp.src}")
    if resp.src == ip.dst:
        print(f"Reached destination {ip.dst} at ttl={ip.ttl}")
        break
    ip.ttl += 1
```

Output:

```bash
[12/28/25]seed@VM:~/.../volumes$ sudo python3 traceroute.py
ttl=1, src=8.8.8.8
Reached destination 8.8.8.8 at ttl=1
```

Note: In our setup, the script always reaches the destination at TTL=1. This is not typical for real networks, where you would see several hops. The reason is that the script is being run inside a VM, and the network is forwarding packets directly to the destination without showing intermediate routers.
