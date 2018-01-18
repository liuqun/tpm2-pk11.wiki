# Build libtpm2-pk11.so with Ubuntu snapcraft
```
sudo apt-get install -y snapcraft
git clone https://github.com/liuqun/tpm2-pk11
cd tpm2-pk11
snapcraft
```

# Test ssh login to your local host
```
ssh-keygen -D libtpm2-pk11.so >> ~/.ssh/authorized_keys
ssh -I libtpm2-pk11.so localhost
```