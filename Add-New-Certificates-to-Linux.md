# Ubuntu 17.10

```console
cd $(mktemp -d)
wget -O- http://example.com/custom_certs.tar.gz | tar xvz
sudo chmod root:root -R *
sudo find . -type f -exec chmod -v 644 {} \;
sudo mv * /usr/share/ca-certificates/
sudo update-ca-certificates --fresh
sudo dpkg-reconfigure ca-certificates
```