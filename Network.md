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
