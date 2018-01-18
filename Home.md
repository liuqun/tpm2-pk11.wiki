# Build libtpm2-pk11.so and its dependences with Ubuntu snapcraft
```
sudo apt-get install -y snapcraft
git clone https://github.com/liuqun/tpm2-pk11
cd tpm2-pk11
snapcraft
snap try --devmode --dangerous
snap list
```

# Install tpm2-tss/abrmd by hand
```
# Copy libsapi*.so libtcti-*.so libmarsh.so
sudo cp prime/lib/lib* /usr/local/lib
# Copy and configure tpm2-abrmd daemon service
sudo cp prime/sbin/tpm2-abrmd /usr/local/sbin/ && sudo ln -s /usr/local/sbin/tpm2-abrmd /usr/sbin/tpm2-abrmd
sudo cp prime/lib/systemd/system/tpm2-abrmd.service /lib/systemd/system/tpm2-abrmd.service
sudo ln -s /lib/systemd/system/tpm2-abrmd.service /etc/systemd/system/multi-user.target.wants/tpm2-abrmd.service
```

# Copy libtpm2-pk11.so to anywhere
```
cp prime/lib/libtpm2-pk11.so ~
```

# Test ssh login to your local host
```
mkdir -p ~/.tpm2
cp config.sample ~/.tpm2/config

ssh-keygen -D libtpm2-pk11.so >> ~/.ssh/authorized_keys
ssh -I ~/libtpm2-pk11.so localhost
```