## [ Track 05 - TESTING ] Bore Gaming Mode Config and Linux Preset, 

### description 
Create bore sysctl config and activate on gaming mode dan install linux headrock preset

### procedure

- add `gamers.conf` to /usr/lib/sysctl.d/99-gaming.conf
- add `preset.conf` to /etc/mkinitcpio.d/linux-headrock.preset

### parameter
- verify `/usr/lib/sysctl.d/99-gaming.conf` file exist after installation
- verify `/etc/mkinitcpio.d/linux-headrock.preset` file exist after installation

**Result: testing**