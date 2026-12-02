# GKI 内核构建：SukiSU Nova + android14-6.1.157（Xiaomi 14）

适配 **Xiaomi 14（houji）** 的 GKI 内核构建仓库，在 GitHub Actions 上构建 `android14-6.1` 的 6.1.157：

| 项目 | 内容 |
|:---|:---|
| 适配机型 | Xiaomi 14（houji），国行 OS4.0.2.0.XNCCNXM 实机适配 |
| 内核 | GKI `android14-6.1`，6.1.157（`2025-12` 安全补丁） |
| Root | [SukiSU Nova](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU)（开 SUSFS 用 `builtin` 分支，否则用 `main`） |
| 默认开启 | SUSFS、KPM、ZRAM 增强（lz4k / lz4kd）、BBG 防格机、CVE-2026-43499 rtmutex 修复 |

## 适配说明

- 版本串（`uname -r`）、构建时间和 AnyKernel3 刷入包里的机型检查（只允许 `houji`）都是按这台机型写的，其他机型不保证可用。
- 换机型需要改三处：`build.yml` 顶部 `STOCK_LOCALVERSION`、`build_time` 默认值，以及 `anykernel/anykernel.sh` 里的 `device.name1`。
- 内核本体是 Google 的 GKI，vendor 模块沿用手机自带的；只要 KMI（`android14-11`）一致就能加载。

## 怎么构建

**手动**：Actions → `构建内核 (SukiSU Nova / android14-6.1.157)` → Run workflow。
上面几项功能都可以单独关掉；`release` 勾上会在构建成功后发 GitHub Release，不勾就只留 artifacts（保留 14 天）。

**自动**：`auto-trigger.yml` 每天 UTC 03:17 检查一次 [SukiSU Nova](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU)（`builtin` 分支）和
[simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)（`gki-android14-6.1` 分支），有新提交就用默认参数触发构建并发布 Release。
上次看到的提交记录在 `sha` 分支的 `latest_sha.txt` 里。

- 自动触发的构建失败了**不会重试**，要等上游下一次更新，或者手动再跑一次。
- GitHub 会在仓库 60 天没有活动后停用定时任务；如果发现自动构建不跑了，到 Actions 页面重新启用，或手动跑一次。
- 想强制跑一次自动流程：手动运行 `上游更新自动构建`，勾选 `force`。

## 产物

Release（或 Actions artifacts）里有：

- `*-AnyKernel3.zip`：用 SukiSU 管理器 / recovery / Kernel Flasher 刷入
- `*-boot.img`：已签名的 boot 镜像（未压缩 Image）
- SukiSU Nova 管理器 APK（`arm64-v8a`，来自 [Codeberg](https://codeberg.org/zako_nya/SukiSU/releases)）、SUSFS 配套模块

## 刷机与救砖

1. 确认手机当前内核是 `6.1.x-android14`（`uname -r`），并备份原厂 boot（fastboot 或 root 下 `dd if=/dev/block/by-name/boot_<槽位>`）。
2. 在 SukiSU 管理器里刷入 AnyKernel3.zip。**KPM 选项选「KPM 补丁」**；选「跟随内核」时 KPM 不会生效，因为 CI 产出的 Image 里只有 `CONFIG_KPM=y`，KernelPatch 部分要靠刷入时打补丁。
3. 重启后在管理器里确认 SUSFS / KPM 状态。

- 如果之前用 LKM 方式修补过 init_boot，里面会留着 `kernelsu.ko`；目前在 Xiaomi 14 上实测与内置的 KernelSU 不冲突。
- 刷坏了：进 fastboot，`fastboot flash boot_<当前槽位> 原厂boot.img`。刷 boot 不会清除数据。
- 版本串（`uname -r`）和构建时间默认与 Xiaomi 14 原厂内核保持一致，见 `build.yml` 顶部 `STOCK_LOCALVERSION` 和 `build_time` 的默认值；换设备时需要改成对应的值。

## 换内核版本

改 `.github/workflows/build.yml` 顶部 `env` 里的四行，让它们互相对应：

```yaml
ANDROID_VERSION: android14
KERNEL_VERSION: "6.1"
SUB_LEVEL: "157"
OS_PATCH_LEVEL: "2025-12"   # 子版本号与补丁月份的对应关系见 Google 的 GKI 发布说明
```

构建日志里会打印同步下来的实际子版本号，和 `SUB_LEVEL` 不一致时会给出警告。
系统 OTA 之后如果手机 `uname -r` 变了，要同步更新 `SUB_LEVEL`、`STOCK_LOCALVERSION` 和 `build_time`（在手机上执行 `uname -r` 和 `cat /proc/version` 即可得到）。
只改 6.1 小版本是安全的；换成别的内核大版本（5.10 / 5.15 / 6.6 / 6.12）需要补回对应的 SUSFS、ZRAM、CVE 补丁逻辑，这个仓库已经删掉了。

## 固定上游提交

最新提交把构建搞坏时，编辑 `config/config`：`custom=true`，填上 `sukisu=` 和 / 或 `gki-android14-6.1=` 的提交哈希。

## 目录

```
.github/workflows/
  build.yml          构建 + 发布（手动触发入口）
  get-manager.yml    下载 SukiSU 管理器和 SUSFS 模块，计算版本号
  auto-trigger.yml   上游有更新就触发 build.yml
config/              固定提交配置、伪装用的 stock config、ZRAM 配置片段
scripts/susfs_fixes/ SUSFS 补丁的上下文修复
security_patch/      CVE-2026-43499 rtmutex 修复
zram/                LZ4 升级补丁
```

## 许可

见 [LICENSE](LICENSE)。
