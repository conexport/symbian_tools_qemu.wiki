# Building on linux
Install zlib, expat, SDL1, libpng, ncruses for i386

Fedora: `sudo dnf install zlib-devel.i686 expat-devel.i686 SDL-devel.i686 glibc-devel.i686 python27.i686 libpng-devel.i686 ncurses-devel.i686`

```git clone -b 0.9 https://github.com/conexport/symbian_tools_qemu
cd symbian_tools_qemu
mkdir build_dir
cd build_dir
cp -r ../nvmemmory .
./configure --disable-kvm --cpu=i386 --target-list=arm-softmmu --with-python=/usr
make
cd nvmemmory
make
```

# Running on linux
Go to Syborg binaries (syborg.dtb etc)

Copy "libnvmemmory.so.1.0" to this folder

Rename "libnvmemmory.so.1.0" to "libnvmemmory.so"

Copy "qemu-system-arm" from build_dir/arm-softmmu to syborg binary folder

Copy the "plugin" folder from symbian_tools_qemu to syborg binary folder

Launch qemu:

`LD_LIBRARY_PATH=. ./qemu-system-arm -M syborg.dtb -kernel syborg_001.minigui-stripped.IMG`

# Building on Windows
You need msys2 installed
(TODO)
