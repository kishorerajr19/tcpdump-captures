# arp-dhcp-captures

Packet captures of ARP and DHCP, taken on an Ubuntu VM and read with tcpdump.

## Files

- `arp-request-reply.pcap`: my VM asks who has the gateway's IP (a broadcast), and the gateway replies with its MAC address.
- `dhcp-renewal.pcap`: my VM asks the router to keep its address (Request), and the router agrees (Ack).

## How to read them

```
tcpdump -nn -e -r arp-request-reply.pcap
tcpdump -nn -e -vvv -r dhcp-renewal.pcap
```

- `-nn` shows addresses and ports as numbers.
- `-e` shows the MAC addresses from the Ethernet header.
- `-vvv` shows the DHCP fields, such as the message type.

## What each capture shows

**ARP**
- A request, sent to the broadcast address `ff:ff:ff:ff:ff:ff`, asking who has the gateway's IP.
- A reply, sent only to my VM, giving the gateway's MAC address.

**DHCP**
- A Request: the VM asks to keep the address it already had.
- An Ack: the router agrees.
- The full exchange has four packets (Discover, Offer, Request, Ack). A renewal skips the first two.

## How I captured them

```
sudo tcpdump -nn -e -i enp0s1 'port 67 or port 68'
nmcli device disconnect enp0s1
nmcli device connect enp0s1
```

ARP: (add the exact command you ran)

## Tools

tcpdump, nmcli, Ubuntu

## Note

MAC addresses are partly hidden in anything pasted here.
