- [[home]]
- [[ssh|net-ssh]]

# Networking
```
curl -v ipv4.icanhazip.com
curl -v -6 ipv6.icanhazip.com
```
# Vendor lookup from mac-addr
```
for i in $(cat mac-addrs ); do echo $i; curl https://api.macvendors.com/$i; echo; sleep 2; done
```
# DNS flush
```
# apple
sudo killall -HUP mDNSResponder;sudo killall mDNSResponderHelper;sudo dscacheutil -flushcache
```
# tcpdump
```
tcpdump -ni en0 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'
tcpdump -i eno2 ether host 'xx:xx:xx:xx:xx:xx'
tcpdump -i eno2 ip host \( 1.2.3.4 or  4.3.2.1 \)
```

```
sudo route del default
sudo route add default gw 10.182.200.1 eth1
traceroute -n -w 1 10.182.200.100

# Connection tests
echo X | telnet -e X 192.168.1.135 3306
nc -v -z -w1 192.168.1.135 3306

# Linux listening Ports
ss -nlt
```

# Get my IP
```
GETIPADDR="dig +short myip.opendns.com @resolver1.opendns.com"
```

### Monitoring tools
- darkstat
- iptraf
- iperf -P
