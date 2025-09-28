🎯 Project Goal

Build a tiny container runtime in Rust that can:
- Create isolated environments using Linux namespaces
- chroot into a custom root filesystem
- Run a specified command in that container

Be runnable like:
```
sudo ./mini-contain run ./rootfs /bin/sh
```
