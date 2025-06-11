For more information related to alpine linux, Please check https://wiki.alpinelinux.org. 

## Script Usage
```
./main.sh <command>
```

### Login
```bash
./main.sh
```

### Reinstalling alpine-proot
```bash
rm -rf $HOME/.alpinelinux_container $HOME/.alpineproot_launchpad
./alpine-proot.sh
```

### Updating alpine-proot
```
curl -fSLo alpine-proot.sh git.io/alpine-proot.sh
rm $HOME/.alpineproot_launchpad
./alpine-proot.sh
```