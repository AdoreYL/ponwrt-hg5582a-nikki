# ponwrt-hg5582a-nikki

通过 GitHub Actions 自动云编译 **烽火 HG5582A / HG5382A**（`fiberhome_hg5382a`）专用 **PonWrt** 固件。

## 本仓库做了什么
- 每次运行时实时拉取最新官方 [`pbs05/ponwrt`](https://github.com/pbs05/ponwrt)（默认 `master` 分支）和 [`nikkinikki-org/OpenWrt-nikki`](https://github.com/nikkinikki-org/OpenWrt-nikki)（`main` 分支）
- 仅编译 **`fiberhome_hg5382a`** 单一机型（省时省空间）
- 开启 **`CONFIG_PACKAGE_kmod-dummy=y`**
- 预装 **`nikki`**、**`luci-app-nikki`**、**`luci-i18n-nikki-zh-cn`**（及 `mihomo` 内核依赖）
- 自动发布 `ponwrt-airoha-an7581-fiberhome_hg5382a-squashfs-sysupgrade.itb`、`kmod-dummy*.apk`（如有）和 `sha256sums` 到 **Releases**

## 手动触发编译
进入 **Actions → Build PonWrt HG5582A Nikki → Run workflow** 即可（首次完整编译约 60~90 分钟，后续有缓存会快很多）。

## 刷入方法
1. 到本仓库 **[Releases](https://github.com/AdoreYL/ponwrt-hg5582a-nikki/releases)** 下载 `*-fiberhome_hg5382a-squashfs-sysupgrade.itb`
2. 打开 PonWrt 后台 **`系统 → 备份与升级`**，上传该 `.itb` 文件刷写即可（不会动 U-Boot 和 `factory` 校准分区）
3. 以后等上游 `pbs05/ponwrt` 官方合并 `kmod-dummy` 后，直接删掉本仓库无缝切回官方固件即可
