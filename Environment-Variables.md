## `HOME`
## `PREFIX`
## `TMPDIR`
## `CONTAINER_PATH`
Default is `$HOME/.alpinelinux_container`

## `CONTAINER_DOWNLOAD_URL` 
URL to AlpineLinux minirootfs download link.

## `ALPINEPROOT_BIND_TMPDIR`
A variable that used to bind Temporary directory. Default is disabled for security reason.

proot UNIX socket may be exposed when enabled. Proceed with cautions.

**Notice**: You will need to rebuild launchpad to apply this effect by removing the launchpad file.

## `ALPINEPROOT_PROOT_OPTIONS`
A variable that used to add another options for [proot](https://proot-me.github.io). By example:

```bash
ALPINEPROOT_PROOT_OPTIONS="-b /media/mnt" ./main.sh
```

**Notice**: You will need to rebuild launchpad to apply this effect by removing the launchpad file.

## `ALPINEPROOT_FORCE`
Force any action such as run as root anyway.

## `ALPINEPROOT_RC_PATH`
Path to `.alpineprootrc` file. Default is `$HOME/.alpineprootrc`

## `ALPINEPROOT_KERNEL_RELEASE`
A variable to fake Kernel Release number. Default is `6.14.0-ap`

**Notice**: You will need to rebuild launchpad to apply this effect by removing the launchpad file.

## `ALPINEPROOT_LAUNCHPAD`
Path to `.alpineproot_launchpad` file. Default is `$HOME/.alpineproot_launchpad`