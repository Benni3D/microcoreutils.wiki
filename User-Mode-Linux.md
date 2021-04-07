**NOTE: As of 2021-04-08 there is no shell implemented. Therefore it is required to install a 3rd-party shell (like dash). Please note that binaries, that are not statically build require additional libraries to be included in the final rootfs.**

### What is user-mode Linux?
User-mode Linux is a port of Linux to Linux.<br>
In other words, it is a binary executable that instead of a kernel binary.<br>
It runs as a standard executable on top of a running Linux instance.

### Building user-mode Linux
1. Download, extract the Linux kernel from [kernel.org](kernel.org) and cd into it.<br>
```
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.11.12.tar.xz
tar -xf linux-5.11.12.tar.xz
cd linux-5.11.12
```
2. Configure a default kernel.<br>
```
make ARCH=um defconfig
```
3. (Optional) Configure the kernel to your liking.<br>
```
make ARCH=um menuconfig
```
4. Build the kernel.<br>
```
make ARCH=um -j$(nproc)
```
5. Copy the kernel
```
cp linux ../linux
cd ..
```

### Creating a virtual drive and arootfs
1. Create and format the virtual drive
```
dd if=/dev/zero of=ubda.img bs=1M count=512
mkfs.ext4 ubda.img
```
2. Mount the virtual drive
```
mkdir ubda
sudo mount ubda.img ubda
```
3. Create a basic filesystem-layout
```
mkdir -p ubda/{proc,sys,dev,boot,etc,tmp,home,root,bin,lib}
mkdir -p ubda/var/{log,lock,cache}
mkdir -p ubda/usr{,/local}/{bin,lib,share,libexec,include}
ln -sf bin ubda/sbin
ln -sf bin ubda/usr/sbin
ln -sf bin ubda/usr/local/sbin
ln -sf ../tmp ubda/var/tmp
chmod 1777 ubda/tmp
```

### Building the microcoreutils
1. Clone this repository and cd into it
```
git clone https://github.com/Benni3D/microcoreutils.git
cd microcoreutils
```
2. Build microcoreutils
```
make
```
3. Install microcoreutils
```
make DESTDIR=$PWD/../ubda install
cd ..
```

### Building dash (the shell)
1. Download & extract dash from [here](https://git.kernel.org/pub/scm/utils/dash/dash.git) and cd into it
```
wget https://git.kernel.org/pub/scm/utils/dash/dash.git/snapshot/dash-0.5.11.3.tar.gz
tar -xf dash-0.5.11.3.tar.gz
cd dash-0.5.11.3
```
2. Configure and build dash
```
./configure --prefix=/ --datarootdir=/usr/share --enable-static --enable-silent-rules
make -j$(nproc)
```
3. Install dash
```
make DESTDIR=$PWD/../rootfs install
cd ..
```

### Preparing and unmounting the virtual drive
1. Change ownership of the virtual drive
```
sudo chown -R root:root ubda
```
2. Umount the virtual drive
```
sudo umount ubda.img
```

### Cleaning up (Optional)
1. Delete the Linux kernel source code
```
rm -rf linux-*
```
2. Delete the dash source code
```
rm -rf dash*
```
3. Delete the microcoreutils source code
```
rm -rf microcoreutils
```

### Starting user-mode Linux
1. Start the newly created operating system
```
./linux mem=256M ubda=ubda.img rw
```
2. Stop the operating system<br>
Currently there is no halt, poweroff and reboot, so we must be creative.<br>
In another terminal:
```
killall linux
```