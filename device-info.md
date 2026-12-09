gaon@gaon-securekr:~/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus$ adb shell uname -m
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.vendor.product.cpu.abilist
aarch64
arm64-v8a
arm64-v8a,armeabi-v7a,armeabi
arm64-v8a,armeabi-v7a,armeabi
gaon@gaon-securekr:~/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus$ adb shell su -c 'zcat /proc/config.gz | grep -E "CONFIG_ARM64|CONFIG_64BIT|CONFIG_COMPAT"'
CONFIG_ARM64=y
CONFIG_64BIT=y
CONFIG_ARM64_PAGE_SHIFT=12
CONFIG_ARM64_CONT_SHIFT=4
CONFIG_COMPAT_BRK=y
CONFIG_COMPAT_OLD_SIGACTION=y
CONFIG_ARM64_ERRATUM_826319=y
CONFIG_ARM64_ERRATUM_827319=y
CONFIG_ARM64_ERRATUM_824069=y
CONFIG_ARM64_ERRATUM_819472=y
CONFIG_ARM64_ERRATUM_832075=y
CONFIG_ARM64_ERRATUM_845719=y
CONFIG_ARM64_ERRATUM_843419=y
CONFIG_ARM64_ERRATUM_855873=y
CONFIG_ARM64_4K_PAGES=y
# CONFIG_ARM64_16K_PAGES is not set
# CONFIG_ARM64_64K_PAGES is not set
CONFIG_ARM64_VA_BITS_39=y
# CONFIG_ARM64_VA_BITS_48 is not set
CONFIG_ARM64_VA_BITS=39
CONFIG_ARM64_SSBD=y
CONFIG_ARM64_SW_TTBR0_PAN=y
CONFIG_ARM64_HW_AFDBM=y
CONFIG_ARM64_PAN=y
# CONFIG_ARM64_LSE_ATOMICS is not set
# CONFIG_ARM64_VHE is not set
CONFIG_ARM64_UAO=y
CONFIG_ARM64_MODULE_CMODEL_LARGE=y
CONFIG_ARM64_MODULE_PLTS=y
CONFIG_COMPAT_BINFMT_ELF=y
CONFIG_COMPAT=y
CONFIG_COMPAT_VDSO=y
CONFIG_COMPAT_NETLINK_MESSAGES=y
# CONFIG_ARM64_PTDUMP is not set
# CONFIG_ARM64_RANDOMIZE_TEXT_OFFSET is not set
CONFIG_ARM64_CRYPTO=y
gaon@gaon-securekr:~/.local/var/pmbootstrap/cache_git/pmaports/device/archived/device-xiaomi-cereus$ 
