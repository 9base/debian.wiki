u-boot
cd u-boot
./make.sh tinker2

kernel
cd kernel
make ARCH=arm64 tinker2_defconfig
make ARCH=arm64 rk3399-tinker_board_2.img -j8

