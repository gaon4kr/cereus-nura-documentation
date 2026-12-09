gaon@gaon-securekr:~$ pmbootstrap status
Channel: edge (pmaports: main)
Device:  xiaomi-cereus (armv7)
UI:      console
systemd: no (openrc selected in pmbootstrap init)
gaon@gaon-securekr:~$ find ~/.local/var/pmbootstrap/cache_git/pmaports \
  -iname '*cereus*'
/home/gaon/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus
/home/gaon/.local/var/pmbootstrap/cache_git/pmaports/device/archived/linux-xiaomi-cereus
/home/gaon/.local/var/pmbootstrap/cache_git/pmaports/device/archived/linux-xiaomi-cereus/config-xiaomi-cereus.armv7
gaon@gaon-securekr:~$ find ~/.local/var/pmbootstrap/cache_git/pmaports \
  -path '*device*' -name 'APKBUILD' | grep cereus
/home/gaon/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus/APKBUILD
/home/gaon/.local/var/pmbootstrap/cache_git/pmaports/device/archived/linux-xiaomi-cereus/APKBUILD
gaon@gaon-securekr:~$ 


gaon@gaon-securekr:~$ cd ~/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus

cat deviceinfo
cat kernel-cmdline.conf
# Reference: <https://postmarketos.org/deviceinfo>
# Please use double quotes only. You can source this file in shell
# scripts.

deviceinfo_format_version="0"
deviceinfo_name="Xiaomi Redmi 6"
deviceinfo_manufacturer="Xiaomi"
deviceinfo_codename="xiaomi-cereus"
deviceinfo_year="2018"
deviceinfo_arch="armv7"

# Device related
deviceinfo_chassis="handset"
deviceinfo_external_storage="true"
deviceinfo_screen_width="720"
deviceinfo_screen_height="1440"

# Bootloader related
deviceinfo_flash_method="mtkclient"
deviceinfo_generate_bootimg="true"
deviceinfo_flash_pagesize="2048"
deviceinfo_header_version="1"
deviceinfo_flash_offset_base="0x40000000"
deviceinfo_flash_offset_kernel="0x00008000"
deviceinfo_flash_offset_ramdisk="0x11b00000"
deviceinfo_flash_offset_second="0x00f00000"
deviceinfo_flash_offset_tags="0x07880000"

bootopt=64S3,32S1,32S1
buildvariant=user







