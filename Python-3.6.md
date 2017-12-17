## Solus

```console
time bash -c '_OLD_DIR=$PWD mkdir -pv $HOME/.local && cd $(mktemp -d) && curl -L https://www.python.org/ftp/python/3.6.3/Python-3.6.3.tar.xz | tar xvJ && cd * && ll && pwd && ./configure --prefix=$HOME/.local/ && make -j $(($(nproc) + 1)) && make install; cd $_OLD_PWD'
```