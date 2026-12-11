# 用 SideInstaller 在 iPhone 上安装汉唐中医（免电脑）

> 适用：iOS 27 及以上**完全不需要电脑** ｜ iOS 17.4–26.7 需要电脑配一次对 ｜ iOS 17.4 以下不支持
> 更新：2026-12-11 ｜ 依据 [SideInstaller 官方仓库](https://github.com/FrizzleM/SideInstaller)与 [官网安装页](https://sideinstaller.net/install.html)（v2.5.0，2026-12-10）

---

## 它是什么，和 SideStore 什么关系

SideStore 一直有个门槛：**必须先用电脑**把它装进 iPhone。很多人没有 Windows 电脑或 Mac，这一步就卡死了。

**SideInstaller 就是来解决这一步的**——它自己是一个 iOS App，在手机上完成「配对 → 签名 → 安装 SideStore」的全过程。装完 SideStore 之后，后续安装 App 和续签都在手机上，和原来一样。

两种工具的分工：

| | 作用 |
|:---|:---|
| **SideInstaller** | 在手机上装 SideStore / LiveContainer，也能直接装单个 IPA |
| **SideStore** | 日常安装、更新、续签你侧载的 App |

---

## 先看你的 iOS 版本

![SideInstaller 路线选择](images/sideinstaller_flow.webp)

| 你的系统 | 能不能用 | 需要电脑吗 |
|:---|:---|:---|
| **iOS 27 及以上** | ✅ 完全支持 | **不需要任何电脑** |
| iOS 26.4 – 26.7 | ⚠️ 支持 | 需要一次，生成 remote pairing 文件 |
| iOS 17.4 – 26.3 | ⚠️ 支持 | 需要一次，生成普通 pairing 文件 |
| iOS 17.4 以下 | ❌ 不支持 | — |

> 查版本：设置 → 通用 → 关于本机 → 软件版本。

**另一条更简单的路**：iOS 27 之前，或者 siboot 那一步失败，官网原本提供「企业证书直装」，但**截至 2026-12-11，官网上 21 个企业证书全部显示「0 currently valid」（无一有效）**。所以现在只有 siboot 这条路可走，别再去找企业证书。

---

## 路线 A：iOS 27 及以上（完全免电脑）

### 准备

1. **a-Shell mini**（App Store 免费）—— 如果它出问题，换完整版 **a-Shell**
2. **WireGuard**（App Store 免费）—— 用来做本地回环
3. Wi-Fi（签名全程必须连 Wi-Fi，蜂窝不行）
4. 你的 Apple ID（建议用闲置小号）
5. 汉唐中医 IPA：[从 Release 下载](https://github.com/jangviktor-web/nihaixia-app/releases/download/v1.11.35/app-1.11.35-8048-unsigned.ipa)

### 第一步：配置 Loopback

以前大家的做法是装 LocalDevVPN，但**它已经在 2026 年 12 月被苹果全球下架**（违反 App 审核指南 2.5.1/2.5.2，理由是「提供支持侧载的功能」）。SideInstaller 从 2.5.0 起改用 WireGuard 承接。

1. 用 Safari 打开 https://sideinstaller.net/loopback 下载 `Loopback.conf`
2. 打开 WireGuard → 右上角 **+** → **从文件或压缩包创建**
3. 选「下载」里的 `Loopback.conf`
4. 把这条隧道**打开（Loopback）**

> 原理：SideInstaller 自己扮演 `127.0.0.1:51820` 的 WireGuard 服务端，把回环流量接回本机，让 iPhone 把它当成「一台电脑发来的连接」。所以 **Loopback 只在 SideInstaller 或 siboot 开着时有效**。另外 WireGuard 在飞行模式下会自动停，别开飞行模式。

### 第二步：开开发者模式

```
设置 → 隐私与安全性 → 开发者模式 → 打开 → 重启
```

如果这一项现在看不到，不要紧——它会**在 siboot 等待配对时自动出现**，那时候再开。

### 第三步：跑 siboot

确认 WireGuard 里 Loopback 是开着的，然后：

1. 打开 **a-Shell mini**
2. 粘贴这一行，按回车：

```
curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
```

3. a-Shell 问「是否允许本地网络」→ **允许**
4. siboot 装好后会自动在 a-Shell 里打开它的页面

### 第四步：安装 SideInstaller

1. 在 siboot 的 **Install** 标签里选 **SideInstaller**
2. 点 **Install**
3. 首次会要「自己和自己配对」：
   - 点 **Start pairing**
   - 屏幕上会出现一个**画中画**窗口显示配对码（它靠画中画保持运行）
   - 去 `设置 → 隐私与安全性 → 开发者模式`，**拉到最底部**，点 **Pair with siboot**
   - 输入锁屏密码 + 画中画里的 6 位数字
   - 设置页显示「已配对」后，回 a-Shell
4. 输入你的 Apple ID 邮箱、密码、验证码
5. 第一次装完，去 `设置 → 通用 → VPN 与设备管理` 信任你的 Apple ID

> 之后每次要用 siboot，在 a-Shell 里输入 `siboot` 就行，配对信息已保存。

### 第五步：打开 SideInstaller 装 SideStore

1. 确认 WireGuard 的 Loopback 开着
2. 打开 **SideInstaller** → 登录同一个 Apple ID
3. 点 **Install SideStore**（或 **Install SideStore + LiveContainer**）
4. 等它跑完，桌面出现 SideStore

---

## 路线 B：iOS 17.4 – 26.7（需要电脑一次）

系统和电脑打一次对，把配对文件导进手机，之后就能在手机上完成安装与续签。

**iOS 26.4 及以上**必须用 **remote pairing** 文件（普通 lockdown 配对文件会被系统在连上 Loopback 后立刻断开）。

### 生成配对文件（在电脑上）

1. 下载 [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest)，装 iTunes（Windows 需要）
2. 数据线连 iPhone，手机上点**信任**
3. 选中设备 → 选 **Remote pairing** → 点 **Create**，过程中保持手机解锁
4. 点 **Save to file…** 保存
5. 用 AirDrop / iCloud 云盘 / 数据线把文件传到 iPhone

> 用 iloader 也行：**Manage Pairing File → Export**，导出的文件同时包含两种类型，都能用。

### 在手机上导入

1. 装 SideInstaller（这条路线下用官网的 IPA + 你已有的签名工具侧载，或者先用企业证书——目前无有效证书，只能靠别的签名途径）
2. 打开 **SideInstaller** → 点 **Import pairing file**（或 **Replace**）→ 选刚传过来的文件
3. 配 Loopback（同路线 A 第一步）
4. 登录 Apple ID → Install SideStore

> ⚠️ 这条路线的尴尬点：**要装 SideInstaller 本身，你还是得有电脑或别的签名途径**。如果你已经有电脑，直接用 [iloader 装 SideStore](sidestore_guide.md) 更快。SideInstaller 的价值主要在 iOS 27+。

---

## 装汉唐中医

SideInstaller 和 SideStore 都能装 IPA。两种方式：

### 方式一：一键链接（最省事）

在 iPhone 的 Safari 里打开这个链接，会把汉唐中医的 IPA 交给 SideInstaller 安装：

```
https://sideinstaller.net/open.html?url=https%3A%2F%2Fgithub.com%2Fjangviktor-web%2Fnihaixia-app%2Freleases%2Fdownload%2Fv1.11.35%2Fapp-1.11.35-8048-unsigned.ipa
```

中间那个 `open.html` 只是中转页（iOS 不允许 `sideinstaller://` 直接点击），它会显示 IPA 的来源域名，确认是 `github.com` 再点继续。

### 方式二：从文件导入

1. Safari 打开 [Release 页面](https://github.com/jangviktor-web/nihaixia-app/releases/tag/v1.11.35)，下载 `app-1.11.35-8048-unsigned.ipa`
2. 文件存到「文件」App → 下载
3. 打开 **SideStore** → **My Apps** → 左上角 **「+」** → 选这个 IPA
   （或打开 **SideInstaller** → **Install IPA** → 选文件）

### 首次启动可能要做两件事

1. **信任证书**：`设置 → 通用 → VPN 与设备管理 → 开发者 App → 你的 Apple ID → 信任`
2. **开发者模式**（iOS 16+）：`设置 → 隐私与安全性 → 开发者模式 → 打开 → 重启 → 输密码`

---

## 每 7 天续签

免费 Apple ID 的证书 7 天到期。过期后 App 打不开，但**数据不丢**。

```
① WireGuard 里 Loopback 打开
② 打开 SideStore → My Apps
③ 点 Refresh All
```

每个 App 右侧会显示剩余天数，变回 **7 DAYS** 就成功了。

> SideInstaller 也能续签：设置里有 **Refresh All Apps**，而且它的工具都做成了**快捷指令动作**，可以配合「自动化」每天定时刷新，不用手动点。

---

## 常见问题

**Q：siboot 那行 curl 报错 / 没有反应？**
先确认三件事：① WireGuard 的 Loopback 是开着的；② a-Shell 有本地网络权限；③ 没开飞行模式。a-Shell mini 出问题就换完整版 a-Shell。

**Q：配对时「Pair with siboot」找不到？**
它只在 siboot 处于等待配对状态时才出现在「开发者模式」页的最底部。点 Start pairing 之后再去设置里找，找不到就把设置页下拉刷新一次。

**Q：登录 Apple ID 报错 / 卡住？**
确认 Loopback 开着、连着 Wi-Fi。旧办法是切 Anisette 服务器（SideStore 设置 → Anisette Servers → 选 jkcoxson → 杀后台重开）。

**Q：Loopback 一关就装不了？**
正常。Loopback 只在 SideInstaller / siboot 前台开着时生效。SideStore 自己也能应答这条隧道——在 SideStore 设置里打开 **EMProxy (WireGuard) Server**。

**Q：能装几个 App？**
免费 Apple ID 限 3 个。用 **LiveContainer + SideStore** 二合一可以突破（App 装在容器里，只占一个名额）。

**Q：为什么不能只在手机上装企业证书版？**
官网 21 个企业证书当前**全部失效**（0 valid）。企业证书随时被苹果吊销，不是可靠路径，这也是 SideInstaller 主推 siboot 的原因。

**Q：安全吗？会不会盗我的 Apple ID？**
官方代码开源，凭据只在本地用于签名、不上传。**但 fork 和转发的 IPA 可以植入窃取代码**。只从这两个地址拿：

- https://sideinstaller.net/
- https://github.com/FrizzleM/SideInstaller

⛔ 有个**假冒站 `sideinstaller.com`**（少一个 `net`），官方明确说它可能是恶意软件。别装。

---

## 和 SideStore 教程怎么选

| 你的情况 | 建议 |
|:---|:---|
| iOS 27+，没有电脑 | **用 SideInstaller**（本文） |
| iOS 27+，有电脑 | 两种都行，iloader 更快（一次搞定，不用跑命令行） |
| iOS 17.4–26.7 | 用 [iloader + SideStore](sidestore_guide.md)，因为 SideInstaller 本身也要靠电脑装 |
| 想给长辈装 | 两个都不建议——7 天不续签就打不开 |

> 无论哪条路，最后都得到同一个结果：手机上有个 SideStore，装 App 靠它，每 7 天续签一次。
