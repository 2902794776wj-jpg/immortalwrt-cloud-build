# immortalwrt-cloud-build

用 GitHub Actions 云编译 **ImmortalWrt 官方源码**（`immortalwrt/immortalwrt`）的模板仓库。  
不需要 fork 庞大的源码仓库：本仓库只放 workflow、配置和可选脚本，构建时临时浅克隆官方源码。

## 使用步骤

1. 在 GitHub 新建一个仓库（可以是 Public 或 Private），把本目录内容推上去：
   ```bash
   git init
   git add .
   git commit -m "init immortalwrt cloud build"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. 仓库页面 → **Actions** → 启用 Actions。
3. 左侧选 **Build ImmortalWrt (Official)** → **Run workflow**：
   - `branch`：官方分支，默认 `openwrt-24.10`（可选 `openwrt-25.12`、`openwrt-23.05`、`master`）
   - `config`：本仓库里的配置路径，默认 `configs/x86-64.config`
   - `packages`：可选，临时追加软件包，如 `luci-app-ddns luci-app-samba4`（自动加 `CONFIG_PACKAGE_` 前缀和 `=y`）
4. 跑完后结果在三处：
   - 仓库 **Releases**：`immortalwrt-<分支>-<日期时间>` 标签下的固件、manifest、sha256sums 和 `config-*.config`
   - **Actions 运行页 → Artifacts**：`firmware-<分支>-<日期时间>`（保留 14 天）
   - 失败时 Artifacts 里有 `logs-*`（`build.log` / `build-serial.log`）

## 怎么改成你的设备

`configs/*.config` 只是“种子配置”，最少三行就够：

```conf
CONFIG_TARGET_qualcommax=y
CONFIG_TARGET_qualcommax_ipq807x=y
CONFIG_TARGET_qualcommax_ipq807x_DEVICE_redmi_ax6000=y
```

找设备符号的方法（任选）：

- 本地已有源码：`make menuconfig` 选好 Target/Subtarget/Device 后保存，把生成的 `.config` 整个放到 `configs/`（完整 `.config` 也能直接用，`make defconfig` 只做补全）。
- 不本地编译：在 GitHub 网页搜源码 `target/linux/<平台>/image/` 下的 `define Device/...`，或按 `configs/x86-64.config` 里的 grep 命令查。
- 已知设备后把种子配置提交，`configs/**` 变更也会自动触发一次构建。

工作流在 `make defconfig` 后会打印实际选中的 `CONFIG_TARGET_*` 行并校验非空，选错符号会直接报错停在那一步，不会白编几小时。

## 概览页温度 / CPU 频率

- 官方 x86/64 默认已带 `autocore` + `lm-sensors`，内核内置 `SENSORS_CORETEMP` / `SENSORS_K10TEMP`：概览页「架构」一行会显示 `CPU 型号 x 核心数 (频率, 温度)`，另有「CPU usage (%)」行，无需额外配置。
- 该显示依赖真实硬件传感器：虚拟机（PVE/ESXi/Hyper-V）通常没有 coretemp 设备，只能显示频率、没有温度。
- 想要独立的「Temperature」行：`files/sbin/tempinfo` 已提供（官方 autocore 只给 ipq/mediatek/qualcommax 安装 tempinfo）。它调用 `sensors coretemp-*` / `k10temp-*` 输出 `CPU: xx.x°C`；`luci.getTempInfo` 检测到 `/sbin/tempinfo` 后即会显示。
- 物理机主板风扇/主板温度另加 `kmod-hwmon-nct6775`（按主板传感器芯片），硬盘温度加 `kmod-hwmon-drivetemp`。
- 更细的多传感器面板/曲线：可装第三方 `luci-app-temp-status`，或官方 `luci-app-statistics` + `collectd-mod-sensors`。

## 可选自定义

- `files/`：原样复制到源码树 `files/`，放 `etc/uci-defaults/` 首次启动脚本、`etc/config/` 默认配置等。
- `diy.sh`：在源码根目录以 `bash` 执行，可改源码、打补丁、追加 `echo "CONFIG_PACKAGE_xxx=y" >> .config`。
- 缓存：自动缓存 `wrt/dl`、`wrt/.ccache`、`wrt/staging_dir/host*`、`wrt/staging_dir/tool*`，同分支复用，第二次构建明显更快；每次保存最多占仓库缓存配额（GitHub 每仓库 10GB，LRU 淘汰）。

## 注意

- 单任务上限 6 小时，workflow 设了 `timeout-minutes: 350`；并行编译失败会自动用 `make -j1 V=s` 重试并输出末尾日志。
- 只会用官方 `feeds.conf.default` 里的源；要加第三方 feed，在 `diy.sh` 里改 `feeds.conf.default` 后再 `./scripts/feeds update -a && ./scripts/feeds install -a`。
- 如果需要“带满血 PPE / 特定下游补丁”的固件，把 `diy.sh` 换成拉取对应补丁，或直接用上游分支仓库的 CI（例如本目录就是通用化改写，可把 `SRC_REPO` 改成 `VIKINGYFY/immortalwrt`、`SRC_BRANCH` 改 `owrt` 复用）。
- 只想要官方成品固件、不改配置：直接用 <https://firmware-selector.immortalwrt.org/> 更快。
