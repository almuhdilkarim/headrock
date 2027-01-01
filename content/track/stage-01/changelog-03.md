## [ Track 03 ] add `bore scheduler` to PKGBUILD, 

### description 
expected build and compiling improvement.

### procedure

- add bore `_srcbore` at PKGBUILD file under `_srcname`
```
_srcname="linux-${pkgver}"
_srcbore="0001-linux7.4-rc7-bore-7.0.6.patch"
```

- change source
```
 source=(
	"https://raw.githubusercontent.com/firelzrd/bore-scheduler/refs/heads/main/patches/stable/${_srcbore}"
  	"https://cdn.kernel.org/pub/linux/kernel/v7.x/${_srcname}.tar.xz"
  	"config.x86_64"
)
```
- add patch to prepare
```
echo ""
echo  "[PATCH 1] --Applying bore scheduler..."
echo ""
patch -Np1 < "../${_srcbore}"
```

- add patch config
```
#
#--[register] BORE Subsystem
#
CONFIG_SCHED_BORE=y
# end of BORE Subsystem
```

### verifying

```
sysctl kernel.sched_bore
```
expected value is `0` or `1`

### parameter
- kernel images build using with bore scheduler support

**Result: passed**