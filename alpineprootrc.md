# alpineprootrc
A file that used for executing a code during alpine-proot startup. Mostly used to fill configuration from [Alpine-proot environment variables](https://github.com/Yonle/alpine-proot/wiki/Environment-Variables). 

This file should be put on host home directory.
## API & Documents
Docs can found at [Environment Variables](https://github.com/Yonle/alpine-proot/wiki/Environment-Variables). The file code should be written in Dash (not Bash). 

## Example of `.alpineprootrc`
```sh
# .alpineprootrc can written in dash.
echo "Hi! I'm starting up...."

ALPINEPROOT_PROOT_OPTIONS="-b /media/usb:/media/cdrom"
ALPINEPROOT_NO_PULSE=1
```