# Networking
```
curl -v ipv4.icanhazip.com
curl -v -6 ipv6.icanhazip.com
```
# DNS flush
```
# apple
sudo killall -HUP mDNSResponder;sudo killall mDNSResponderHelper;sudo dscacheutil -flushcache
```
# tcpdump
```
tcpdump -ni en0 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'
```