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

 