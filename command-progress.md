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


deviceinfo_chassis="handset"
deviceinfo_external_storage="true"
deviceinfo_screen_width="720"
deviceinfo_screen_height="1440"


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


gaon@gaon-securekr:~/.local/var/pmbootstrap/cache_git/pmaports$ cd ~/.local/var/pmbootstrap/cache_git/pmaports

echo "=== DEVICEINFO ==="
cat device/archived/device-xiaomi-cereus/deviceinfo

echo "=== DEVICE APKBUILD ==="
cat device/archived/device-xiaomi-cereus/APKBUILD

echo "=== KERNEL CMDLINE ==="
cat device/archived/device-xiaomi-cereus/kernel-cmdline.conf
=== DEVICEINFO ===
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

=== DEVICE APKBUILD ===
# Archived: Kernel does not build anymore
# Reference: <https://postmarketos.org/devicepkg>
maintainer=""
pkgname=device-xiaomi-cereus
pkgdesc="Xiaomi Redmi 6"
pkgver=5
pkgrel=0
url="https://postmarketos.org"
license="MIT"
arch="armv7"
options="!check !archcheck"
depends="
	linux-xiaomi-cereus
	mkbootimg
	postmarketos-base
	msm-fb-refresher
"
makedepends="devicepkg-dev"
source="
	deviceinfo
	kernel-cmdline.conf
"

build() {
	devicepkg_build $startdir $pkgname
}

package() {
	devicepkg_package $startdir $pkgname
}

sha512sums="
e237272ca1fb417a6c52cb922cbdb734d990fec9af062ade01a2b4de0ad4fc1c97ab4a9b1cbc35011dd0a8a59e9e0bdbc8d8134fd89204f875efa716ec58c0c6  deviceinfo
53613c64bafe42607cca461b62ed97a3f653b50f0cad9b38c13f61ef12438c7c624afb8ecc7cc53d8c9de45f270a0456f43ee003df20f17928d088e15735504e  kernel-cmdline.conf
"
=== KERNEL CMDLINE ===
bootopt=64S3,32S1,32S1
buildvariant=user
gaon@gaon-securekr:~/.local/var/pmbootstrap/cache_git/pmaports$ 






