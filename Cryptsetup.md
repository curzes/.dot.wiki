# Cryptsetup


```
$ sudo cryptsetup luksFormat /dev/sdaX
```

```
$ sudo cryptsetup open /dev/sdaX <name>

$ sudo mount /dev/mapper/<name> <dir>
```