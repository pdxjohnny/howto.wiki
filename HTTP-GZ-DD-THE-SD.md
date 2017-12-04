# **WARNING INSECURE** (see TODOs at bottom)
> https://www.youtube.com/watch?v=3Nnv57CAegk

### Computer 1

Find your IP address (or see [Forwarding-Hax]) so that you know where
to request from.

```console
$ ip a
```

Navigate to where your files are.

```console
$ export PORT=8000
$ python2 -m SimpleHttpServer $PORT || python3 -m http.server $PORT
```

### Computer 2

```console
$ export PORT=8000
$ export FILE="something.img.gz"
$ curl "http://<IP address from Computer 1, example: 10.0.0.153>:$PORT/$FILE" | \
  zcat | sudo dd status=progress of=/dev/sdb
```

`/dev/sdb` is the block device you are writing to, in this case your SD card.

The curl command above pipes through `zcat` so that we can decompress a
the gziped file.

> TODO
>   INSECURE
>     Add HTTPS configuration