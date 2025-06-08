For more information related to alpine linux, Please check https://wiki.alpinelinux.org. 

## Script Usage
```
./main.sh -h
Usage: su [options] [-] [username [args]]

Options:
  -c, --command COMMAND         pass COMMAND to the invoked shell
  -h, --help                    display this help message and exit
  -, -l, --login                make the shell a login shell
  -m, -p,
  --preserve-environment        do not reset environment variables, and
                                keep the same shell
  -s, --shell SHELL             use SHELL instead of the default in passwd

If no username is given, assume root.
```
### Login
```bash
./main.sh
```
Or
```
./main.sh [username]
```

### Reinstalling alpine-proot
```bash
rm -rf $HOME/.alpinelinux_container $HOME/.alpineproot_launchpad
./alpine-proot.sh
```