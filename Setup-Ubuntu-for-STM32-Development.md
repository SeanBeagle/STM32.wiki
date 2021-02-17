### Install Dependencies
```
sudo apt install git build-essential libusb-1.0.0-dev cmake
```

### Install GCC Compiler for ARM
```
sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi
```

### Install STLINK

```bash
# Download stlink
cd ~/dev/embedded
git clone git@github.com:texane/stlink.git
cd stlink
# Build stlink
make release
cd build/Release && make install DESTDIR=_install
# Add stlink to $PATH
echo "#STLINK" >> ~/.bashrc
echo "export PATH=\$PATH:$HOME/stlink/build/Release/_install/usr/local/bin" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:$HOME/stlink/build/Release/_install/usr/local/lib" >> ~/.bashrc
```

### REFERENCES
[A Template Project for STM32F103 on Linux](https://blog.gypsyengineer.com/en/diy-electronics/a-template-project-for-stm32f103-on-linux.html)