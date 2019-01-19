# SSH Notes

```
# agent
ssh-add -L
ssh-add ~/.ssh/key.pem
ssh -A ... or add ForwardAgent yes to ~/.ssh/config

# gen a new key to a file
ssh-keygen -f ~/.ssh/myfile.pem

# get public key from pem file
ssh-keygen -y -f prod-dairy.pem |pbcopy

```
## AWS code-commit 
```
# .ssh/config snipet
# 
Host aa
     HostName x.x.x.x
     User ubuntu
     IdentityFile ~/.ssh/mykey.pem

Host git-codecommit.*.amazonaws.com
  User xxx
  IdentityFile ~/.ssh/aws_key

# End


```
