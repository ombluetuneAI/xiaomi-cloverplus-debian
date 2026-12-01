# xiaomi-cloverplus-debian

小米平板 4 Plus LTE（M1806D9PE，设备代号 cloverplus）的 Debian 用户数据镜像。

这些包是压缩过的 userdata 镜像，**不是** TWRP 卡刷包，里面也没有 `boot.img`。解压后用 fastboot 刷入：

```bash
gunzip -k debian-rootfs-xiaoxu-xfce-x11-slim.img.gz
fastboot flash userdata debian-rootfs-xiaoxu-xfce-x11-slim.img
fastboot reboot
```

请不要刷 boot。若当前是官方 postmarketOS（内核 6.19.10），需要先有配套的 7.0.14 boot，再只刷 userdata；内核模块对不上时系统无法正常启动。刷入会覆盖整个 userdata 分区，不是在现有系统上增量升级。

发布文件和 SHA-256 见 [Releases](https://github.com/ombluetuneAI/xiaomi-cloverplus-debian/releases)。
