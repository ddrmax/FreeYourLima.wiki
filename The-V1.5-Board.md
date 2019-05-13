More information coming soon (Photos)

# Hardware side

## Processor
### Rockchip RK 3229
- Frequency : 1.5 Ghz (frequency to be confirmed)
- Cores : 4
- Architecture :  Cortex-A7 (armv7hf) with VFP (FPU) and NEON support
- GPU: ARM Mali-400MP2
- Ethernet: 100Mbps (Not used)
Video encoding: (1080p) H264, (?) MVC, (?) VP8

## RAM
### 512 MB RAM
- DDR3L
- 2x 256MB CHIPS
- PN : [SEC 628 K4B2G1646F-BYMA](https://www.samsung.com/semiconductor/dram/ddr3/K4B2G1646F-BYMA/)
- Frequency : 800Mhz

## Internal Storage
### 8GB eMMC
- PN:Samsung [KLM8G1WEPD-B031](https://www.samsung.com/semiconductor/estorage/emmc/KLM8G1WEPD-B031/)
- eMMC version: 5.0
- Interface HS200

## Ehernet
- Chip Realtek [RTL8211E](https://datasheet.lcsc.com/szlcsc/Realtek-Semicon-RTL8211E-VB-CG_C90735.pdf)
- Gigabit Ethernet

# Software side

## Boot and base distribution
- Personalized UBoot (RK3229 with no video)
- Linux Kernel: Linux version 3.10.0 (yocto@yocto.lima) (gcc version 5.3.0 (GCC) ) #1 SMP PREEMPT Wed May 24 20:36:23 CEST 2017
- Linux Distribution: Yocto Project Poky Krogoth 15.0.1 (2.1.1)

## EMMC partitions:
* mmcblk0: mmc0:0001 8WPD3R 7.28 GiB 
*     uboot: 			0x000400000 -- 0x000800000 (4 MB)
*     trust: 			0x000800000 -- 0x001000000 (8 MB)
*     dt: 			0x001000000 -- 0x002000000 (16 MB)
*     dt-backup: 		0x002000000 -- 0x003000000 (16 MB)
*     kernel: 		0x003000000 -- 0x007000000 (64 MB)
*     kernel-backup: 	        0x007000000 -- 0x00b000000 (64 MB)
*     system: 		0x00b000000 -- 0x08b000000 (2048 MB)
*     system-backup: 	        0x08b000000 -- 0x10b000000 (2048 MB)
*     kpanic: 		0x10b000000 -- 0x10b400000 (4 MB)
*     maddr: 			0x10b400000 -- 0x10b500000 (1 MB)
*     user: 			0x10b500000 -- 0x1d1c00000 (3175 MB)
## Memory Mapping 
* ddrfreq: normal 798MHz video_1080p 0MHz video_4k 0MHz dualview 0MHz idle 0MHz suspend 0MHz reboot 798MHz
* Memory: 132MB 379MB = 511MB total
* Memory: 492540k/492540k available, 30724k reserved, 0K highmem
*  Virtual kernel memory layout:
*     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
*     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
*     vmalloc : 0xe0800000 - 0xff000000   ( 488 MB)
*     lowmem  : 0xc0000000 - 0xe0000000   ( 512 MB)
*     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
*     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
*          .text : 0xc0008000 - 0xc0609788   (6150 kB)
*          .init : 0xc060a000 - 0xc064d174   ( 269 kB)
*          .data : 0xc064e000 - 0xc06ad0b0   ( 381 kB)
*          .bss : 0xc06ad0b0 - 0xc07a13b0   ( 977 kB)

# Photos
## Cover

![Cover](https://raw.githubusercontent.com/ddrmax/FreeYourLima/master/Photos/20190513_123708.jpg)

## Front Side

![Front Side](https://raw.githubusercontent.com/ddrmax/FreeYourLima/master/Photos/20190513_123730.jpg)

## Back side

![Back side](https://raw.githubusercontent.com/ddrmax/FreeYourLima/master/Photos/20190513_123742.jpg)

## Back Side (with Shield)

![Back Side With Shield](https://raw.githubusercontent.com/ddrmax/FreeYourLima/master/Photos/20190513_123836v2.jpg)