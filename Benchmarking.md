The [advanced-benchmark](https://github.com/lucas-clemente/quic-go/tree/advanced-benchmark) branch adds benchmarks on a range of realisitic network conditions. It uses netem, so it can only be used on Linux.

Furthermore, it's necessary to have root privilege to execute netem. The following solution is far from optimal, but works fine if you don't care about security (e.g. if you're running the benchmarks in a virtual machine).
1. Add the following lines to */etc/sudoers*:
```
Defaults env_keep += "GOPATH"
Defaults env_keep += "GOROOT"
Defaults secure_path= %add your $GOROOT/bin in front%
```
2. Add the file */etc/sudoers.d/%USERNAME%* with the following contents:
```
%USERNAME% ALL=(ALL) NOPASSWD:ALL
```

Tested on Ubuntu 17.10.