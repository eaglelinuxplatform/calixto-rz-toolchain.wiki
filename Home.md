## **Host System Requirements** ##

   Host machine running a GNU/Linux OS preferably Ubuntu 20.04 
>Please ensure you have git installed in your host machine

```
$ sudo apt-get install git

```
> Download toolchain from below link
https://drive.google.com/file/d/1QJbLZEnB4rqKBdR5NfpayUxql-EQm7w3/view?usp=drive_link

```
* [RZ_G2L_V2L_Toolchain](https://drive.google.com/file/d/1QJbLZEnB4rqKBdR5NfpayUxql-EQm7w3/view?usp=drive_link)

```

> Install the Cross Compiler Toolchain

```
$ cd calixto-rzg2-toolchain
$ ./poky-glibc-x86_64-core-image-bsp-aarch64-smarc-rzg2l-toolchain-3.1.17.sh

```

> Setting up the Cross Compiler Toolchain

```
$ source TOOLCHAIN_INSTALLED_PATH/poky/3.1.17/environment-setup-aarch64-poky-linux

```