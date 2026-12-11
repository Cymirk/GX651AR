# Linux Kernel 7.3.8 Fedora 45
# Bios Version 310
Record linux patches and keep it fully documented.
Some of these patches have already been sent upstream. When upstream reaches Main linux kernel, patches will be removed to avoid confusion. (Check README.md for exact info)

keyboard brightness and other vendor buttons needs GHOUL's patch for both wired and wireless.

## Many thanks to the OGC community for all the help!

```BOOT_IMAGE=(hd0,gpt2)/vmlinuz-7.3.8-300.fc45.x86_64 root=UUID=8ea07e50-f12e-4ecc-8534-5611ae88da54 ro rootflags=subvol=root rd.luks.uuid=luks-496ef384-094e-4064-9100-d4cc8594b83b rhgb quiet xe.enable_psr=0 rd.driver.blacklist=nouveau,nova_core modprobe.blacklist=nouveau,nova_core```

# Hardware Notes
Laptop has an "Accelerometer" 
Device: Intel(R) Integrated Sensor Solution
PCI ID: PCI\VEN_8086&DEV_E345
Driver: Intel, version 5.8.62.0
INF: oem16.inf
Service: IsHood
Location: PCI bus 0, device 18, function 0 
