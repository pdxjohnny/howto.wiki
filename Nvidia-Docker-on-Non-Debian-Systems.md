```bash
bash << 'EOF'
install () {
  git clone git@github.com:NVIDIA/${1}.git
  cd $repo
  git checkout gh-pages
  sudo dpkg -i --force-all debian9/amd64/*${2}*.deb
  cd ..
}

repo="libnvidia-container"
version="1.0.0~alpha.2-1"
install $repo $version

repo="nvidia-container-runtime"
version="1.1.1+docker17.12.0-1"
install $repo $version

repo="nvidia-docker"
version="2.0.2+docker17.12.0-1"
install $repo $version

sudo systemctl restart docker
sudo ln -s /usr/lib64/x86_64-linux-gnu/libnvidia-container.so.1 /usr/lib/
docker run --runtime nvidia alpine /bin/echo 'Success!
EOF
```