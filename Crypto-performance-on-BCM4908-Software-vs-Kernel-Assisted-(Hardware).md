For RT-AC86U:

With OpenSSL, the performance of Kernel-Assisted (Hardware) based isn't great.  Even though BCM4906/8 is based on ARM 64bit architecture (ARMV8) with extensions for crypto blocks such as aes, sha1, sha256, sha512, ghash etc, the overhead of making calls into kernel, the setup and the "synchronous" nature of using kernel-based crypto engines isn't as good as purely userspace software based version.

Below are some benchmark from Hardware vs Software:

```console
[devcrypto (HW assisted)]
time openssl speed -evp aes-128-cbc -elapsed
You have chosen to measure elapsed time instead of user CPU time.
Doing aes-128-cbc for 3s on 16 size blocks: 184060 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 64 size blocks: 178573 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 256 size blocks: 170452 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 1024 size blocks: 143034 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 8192 size blocks: 67319 aes-128-cbc's in 3.02s
OpenSSL 1.0.2u  20 Dec 2019
built on: reproducible build, date unspecified
options:bn(64,32) rc4(ptr,char) des(idx,cisc,16,long) aes(partial) idea(int) blowfish(ptr) 
compiler: /opt/toolchains/crosstools-arm-gcc-5.3-linux-4.1-glibc-2.22-binutils-2.25/usr/bin/arm-buildroot-linux-gnueabi-gcc -fPIC -DOPENSSL_PIC -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -O3 -Wall -DL_ENDIAN -march=armv8-a -fomit-frame-pointer -mabi=aapcs-linux -marm -ffixed-r8 -msoft-float -D__ARM_ARCH_8A__ -O2 -DOPENSSL_NO_BUF_FREELISTS -ffunction-sections -fdata-sections -DHAVE_CRYPTODEV -DUSE_CRYPTDEV_DIGESTS -DOPENSSL_NO_ERR -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DAES_ASM -DBSAES_ASM -DGHASH_ASM
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
aes-128-cbc        975.15k     3784.33k    14448.91k    48498.95k   182608.36k
real	0m 15.15s
user	0m 0.41s
sys	0m 4.62s

[software based]
time openssl speed -evp aes-128-cbc -elapsed
You have chosen to measure elapsed time instead of user CPU time.
Doing aes-128-cbc for 3s on 16 size blocks: 18725414 aes-128-cbc's in 3.04s
Doing aes-128-cbc for 3s on 64 size blocks: 15160688 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 256 size blocks: 4628989 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 1024 size blocks: 1479117 aes-128-cbc's in 3.02s
Doing aes-128-cbc for 3s on 8192 size blocks: 164823 aes-128-cbc's in 3.02s
OpenSSL 1.0.2u  20 Dec 2019
built on: reproducible build, date unspecified
options:bn(64,32) rc4(ptr,char) des(idx,cisc,16,long) aes(partial) idea(int) blowfish(ptr) 
compiler: /opt/toolchains/crosstools-arm-gcc-5.3-linux-4.1-glibc-2.22-binutils-2.25/usr/bin/arm-buildroot-linux-gnueabi-gcc -fPIC -DOPENSSL_PIC -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -O3 -Wall -DL_ENDIAN -march=armv8-a -fomit-frame-pointer -mabi=aapcs-linux -marm -ffixed-r8 -msoft-float -D__ARM_ARCH_8A__ -O2 -DOPENSSL_NO_BUF_FREELISTS -ffunction-sections -fdata-sections -DOPENSSL_NO_ERR -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DAES_ASM -DBSAES_ASM -DGHASH_ASM
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
aes-128-cbc      98554.81k   321286.10k   392391.12k   501528.41k   447096.03k
real	0m 15.20s
user	0m 7.28s
sys	0m 0.18s
```

As observed above, software based are WAY faster than hardware based.  Also as observed user(space) vs sys (kernel space / hardware) time, the software based versions spent all its time in userspace, where as the hardware based version spent most its time in kernel space.

At this moment, at least with BCM4906/8 processors and current the kernel architecture for crypto blocks, 

It's not ideal to enable HW-Assisted for RT-AC86U! :(