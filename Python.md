# Python Notes
## Docs
(Python3 Tutorial)[https://docs.python.org/3/tutorial/index.html]
## Paths
```
print "\n".join(sys.path)
```
## get IP
```
hostname -I
python -c "import socket; s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.connect(('8.8.8.8', 80)); print(s.getsockname()[0]); s.close()"
```