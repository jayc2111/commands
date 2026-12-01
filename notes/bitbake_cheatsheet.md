
# bitbake cheatsheet

| command | description |
| - | - |
| `bitbake -c listtasks <recipe>` | show a list of all tasks for recipe |
| `bitbake target --runall=fetch` | only run fetch |
| `bitbake -f -c fetch <recipe>` | force running a fetch |
| `bitbake virtual/kernel -c compile -f` | force recompiling kernel |

[many bitbake options](https://wiki.koansoftware.com/index.php/Bitbake_options)

## main tasks
```sh
bitbake -c <task> <recipe>
```
- fetch
- configure
- compile
- build
- install

### cleaners
- clean
- cleansstate
- cleanall

### furthermore
- swuimage
- image_wic
- populate_sdk (note: only works for image recipes)


## working variables directories
| variable | description |
| - | - |
|`${B}` | build directory - folder where OpenEmbedded put output binaries, usually same as ${S} |
|`${BPN}` | base recipe name without prefixes and suffixes |
|`${BP}` | ${BPN}-${PV} - base recipe name |
|`${D}` | ${WORKDIR}/image - destination directory |
|`${PN}` | recipe/ package name |
|`${PV}` | recipe/ package version |
|`${PR}` | recipe/ package revision |
|`${S}` | ${WORKDIR}/${BP} (source directory) |
|`${T}` | ${WORKDIR}/temp |
|`${TMPDIR}` | ${TOPDIR}/tmp (directory on build folder) |
|`${WORKDIR}` | work directory in which the OpenEmbedded build system builds a recipe. |
|`${UNPACKDIR}` |  |
[variable glossary](https://docs.yoctoproject.org/ref-manual/variables.html#)

### installation variables
| variable | description |
| - | - |
|`${sysconfdir}` | typically `/etc` |
|`${localstatedir}` | typically `/var` |
|`${libdir}` | typically `/usr/lib` |
|`${bindir}` | typically `/usr/bin` |
|`${datadir}` | typically `/usr/share` |
|`${base_bindir}` | typically `/bin` |

[installation_variables](https://wiki.koansoftware.com/index.php/Directories_and_installation_variables)

:notebook: sysroot on yocto build path: `build/tmp/work/<platform-os>/<image>/<version>/rootfs`

## logging
`bbplain`, `bbnote`, `bbwarn`, `bberror`, `bbfatal`, `bbdebug`

```python
bb.warn("*****")
bb.warn(variable)
```

```bash
bbwarn "${VARIABLE}"
bbwarn "========="
```

## simple .bbappend
```
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"

SRC_URI:remove = "gitsm://git@<url>;protocol=ssh;branch=main;name=<repo-name>"

SRC_URI += " \
  gitsm://git@<url>;protocol=ssh;branch=<new>;name=<repo-name> \
"

SRCREV = "<>"
```

## Q: how to show a list of all recipes?
```sh
bitbake-layers show-recipes > list.txt
```

## Q: how to inspect the content of a *wic* file?
### option1: use wic-tool
Look at partitions:
```sh
wic ls build/tmp/deploy/images/<platform>/<image>.rootfs.wic
```

list what's on partition 2 under `/usr/lib`:
```sh
wic ls build/tmp/deploy/images/<platform>/<image>.rootfs.wic:2/usr/lib
```
### option2: mount image to loopback device
find first unused loopback device:
```sh
losetup -f
```
set up loopback device:
```sh
sudo losetup -P /dev/loop<num> <image>.rootfs.wic
```
mount it:
```sh
sudo mount /dev/loop<num>p<partition_num> <mountpoint>
```

clean up:
```sh
sudo umount <mountpoint>
sudo losetup -d /dev/loop<num>
```

inspect all loopback devices:
```sh
lsblk
sudo losetup -a
```
[script on github](https://gist.github.com/svagionitis/4781950458fce4d91993303783f7f0e0)

## Q: how to find .config for compiling kernel modules?
```sh
cp build/tmp/work/<platform>-oe-linux/<linux>/<version>/<name>-build/.config <linux>/
cp build/tmp/work/<platform>-oe-linux/<linux>/<version>/<name>-build/Module.symvers <linux>/
#make olddefconfig ?
make prepare
make modules_prepare
make M=<path> modules
```
## Q: How to find out, which files are packaged by the recipe?
```sh
oe-pkgdata-util list-pkg-files <pkg-name>
```
see also: `bitbake -g <image> && cat pn-buildlist`

# see also
[cheatsheet_github](https://gist.github.com/Scott31393/e7e3c952cee327fe0496ae09e3e839cd)
