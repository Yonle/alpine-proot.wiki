# alpineprootrc
A file that gets loaded before loading proot environment, Mostly used to fill configuration from [Alpine-proot environment variables](https://github.com/Yonle/alpine-proot/wiki/Environment-Variables). 

This file must be put in host's home directory.
## API & Documents
Docs can found at [Environment Variables](https://github.com/Yonle/alpine-proot/wiki/Environment-Variables). The file code should be written in Bash.

## Example of `.alpineprootrc`
```sh
echo "Hi! Starting...."

ALPINEPROOT_PROOT_OPTIONS="-b /proc"
```