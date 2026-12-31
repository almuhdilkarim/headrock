## [ Track 01 ] build base kernel, 

### description 
Testing build with current PKBUILD and Actions

### procedure
 - Create PKGBUILD for linux celeritas
 - Create Actions for linux celeritas
 - Create config.x86_64 for linux celeritas
 - Create config.preset for linux celeritas
 - Testing actions build

### parameter
 - kernel images build successfull and preserve installation file to repo artefact  

**Result: passed**



## [ Track 02 ] add `ccache` to builder.yml, 

### description 
expected build and compiling improvement.

### procedure
 - try build with without and with `ccache` at builder.yml
 - compare time beetween use `ccache` and wihtout `ccache`  

### parameter
 - kernel images build using cache must consume lowes time better thank wihtout used it

### details
- without cacche : 2h 5m  22s
- with cacche    : 1h 29m 13s

**Result: passed**


## [ Track 03 - TESTED ] add `bore scheduler` to PKGBUILD, 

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
	"radova-glitch.patch"
	"radova-clears.patch"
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


### parameter
 - kernel images build using with bore scheduler support

### details
- without cacche : 2h 5m  22s
- with cacche    : 1h 29m 13s

**Result: testing**

 