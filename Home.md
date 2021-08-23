
Welcome to the alpine-proot wiki!
Here you will find some how-to do a thing in alpine-proot.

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
### Logging in
```bash
./main.sh
```
Or
```
./main.sh [Username]
```
## Requirement for Installation
* Atleast [PRoot](https://proot-me.github.io) v5+ is installed in your host
* Atleast [Bash](https://www.gnu.org/software/bash/) 5.x installed
* Atleast [libcurl](https://curl.se/libcurl/) is installed.
* A working Internet Connection

## Beginner Installation
Make sure that [bash](https://www.gnu.org/software/bash), [curl](https://curl.se), and [PRoot](https://proot-me.github.io) is installed at your host (Main session). Working Network connection is required in order to download Alpine minirootfs.

[PulseAudio](https://en.wikipedia.org/wiki/PulseAudio) may required in your host if you want Sound Support. 

### Installing alpine-proot
```bash
curl -Lo alpine-proot.sh git.io/alpine-proot.sh

chmod +x alpine-proot.sh
```

### Launching alpine-proot
```bash
./alpine-proot.sh
```

### Reinstalling alpine-proot
```bash
rm -rf $HOME/.container
./alpine-proot.sh
```

## Need help ?
Our community is ready to help you out. You may check the community at [here](https://github.com/Yonle/alpine-proot/wiki/Community)