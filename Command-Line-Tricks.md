### Capitalize First Letter of Every Word

```console
python -c 'import sys; [print(" ".join([w[0] + (w[1:]).lower() for w in l.split()])) for l in sys.stdin]'
```