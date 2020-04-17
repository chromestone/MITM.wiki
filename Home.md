Welcome to the MITM wiki!

Dumping my knowledge of initial network setup here just in case:

```bash
/root/network/ipconf_public
# umd 37 may change
/root/network/nat_mitm <public ip> 172.20.0.123 UMD37 10000
```

If you screw up NAT:

```bash
/root/network/nat_reset
```

By the way here is an example to run this:

```bash
node mitm/index.js HACS202_B 10000 172.20.0.123 101 true scramble_all.js
```

Random:

```bash
iptables -A INPUT -s [attacker IP] -p tcp -d 172.20.0.1 --dport [MITM port] -j DROP
pct restore 109 /var/lib/vz/dump/vzdump-lxc-109-2020_04_17-11_01_00.tar --storage local-lvm
```

I think Derek is very awesome.
