# 用 SideStore 在 iPhone 上安装汉唐中医（完整教程）

> 适用：iOS 15.0 及以上 / iPhone 或 iPad ｜ 需要一台电脑 ｜ 不需要越狱，不需要付费开发者账号
> 更新：2026-12-11 ｜ 依据 [SideStore 官方文档](https://docs.sidestore.io/zh/docs/installation/install)与 [iloader 官方仓库](https://github.com/nab138/iloader)

---

## 先看清楚：这条路适合谁

Apple 不允许安装没有签名的 App。Apple 的 Release 里那个 `app-1.11.35-8048-unsigned.ipa` 是**未签名**的，直接装会报 `kAMDMissingCodeSigningEntitlementError`。

SideStore 做的事，是**用你自己的 Apple ID 给这个 IPA 签一次名**，让它能在你的 iPhone 上运行。它走的是苹果给开发者准备的正规签名机制，不是漏洞。

| | 说明 |
|:---|:---|
| ✅ 适合 | 自己用、帮几个懂电脑的朋友装、愿意每 7 天点一下续签 |
| ❌ 不适合 | 给父母长辈装（7 天不续签会打不开，要他们自己操作不现实）、公开分发给大量用户 |
| 代价 | 首次需要电脑 + 数据线；每 7 天在手机上续签一次（约 1 分钟） |
| 风险 | 苹果对侧载有风控，个别账号可能签名失败；**强烈建议用一个闲置 Apple ID**，不要用日常主账号 |

如果以上可以接受，继续往下。

---

## 准备工作（缺一不可）

![SideStore 安装总流程](images/sidestore_flow.webp)

| # | 东西 | 说明 |
|:---|:---|:---|
| 1 | iPhone / iPad | iOS **15.0 及以上**，已设置锁屏密码 |
| 2 | 一台电脑 | Windows 10/11（64 位）或 macOS；**32 位 Windows 和 Windows on ARM 不支持** |
| 3 | 数据线 | 原装或认证线，第三方劣质线会导致设备识别失败 |
| 4 | Apple ID | 免费账号即可。**建议专门注册一个小号**用于侧载 |
| 5 | Wi-Fi | 手机和电脑连**同一个** Wi-Fi。蜂窝网络不行——SideStore 依赖设备内的本地 VPN 通信 |
| 6 | 汉唐中医 IPA | 从 [Releases](https://github.com/jangviktor-web/nihaixia-app/releases/tag/v1.11.35) 下载 `app-1.11.35-8048-unsigned.ipa`（约 27 MB） |

---

## 第一步：电脑装 iTunes 和 iloader

**Windows** 必须先装 iTunes（提供与 iPhone 通信的驱动），从 [Apple 官网](https://www.apple.com/itunes/)或 Microsoft Store 下载，装完不用登录。macOS 跳过这步。

然后装 **iloader**，只从官方仓库下载：

- 下载页：https://github.com/nab138/iloader/releases
- Windows 选 `.msi`（推荐）或 `.exe`；macOS 选 `.dmg`

> ⛔ 不要从网盘、公众号、第三方站点下载 iloader 或 SideStore。它们经手你的 Apple ID 凭据。

装好后打开，第一件事把语言切成「简体中文」（设置 → Language）。

---

## 第二步：连接手机，装 SideStore

1. 数据线连上 iPhone，手机上弹「要信任此电脑吗」→ 点**信任**，输入锁屏密码
2. iloader 左上角登录你的 Apple ID（开启双重认证的会要求输入验证码）
3. 确认顶部识别到你的设备（显示机型名称）
4. 在安装器一栏选 **「SideStore (Stable)」**
5. 等进度条走完，提示「操作完成」

> 等待期间保持：① 数据线不要拔；② 手机保持亮屏不锁屏；③ 电脑不要休眠。这三点能避开绝大多数「莫名其妙失败」。

装完后手机桌面会出现 SideStore 图标（此时是灰色的，点不开，正常）。

---

## 第三步：手机上信任证书

![iPhone 关键设置路径](images/sidestore_paths.webp)

这一步不做，后面所有 App 都打不开。

```
设置 → 通用 → VPN 与设备管理 → 开发者 App → 选你的 Apple ID → 信任
```

（iOS 15 及更早版本这一项叫「设备管理」）

信任完成后，SideStore 图标变亮，可以打开了。

---

## 第四步：配置本地回环（WireGuard + Loopback）

SideStore 靠设备内的一条本地回环与系统服务通信，**安装、刷新应用时必须让它保持开启**。

> ⚠️ **LocalDevVPN 已在 2026 年 12 月被苹果全球下架**（违反 App 审核指南 2.5.1 / 2.5.2，理由是「提供支持侧载的功能」）。手机里已经装着它的可以继续用、**千万别卸载**——一旦卸载就装不回来了；新装的用户改走 WireGuard。

1. App Store 装 **WireGuard**（免费）
2. Safari 打开 https://sideinstaller.net/loopback 下载 `Loopback.conf`
3. WireGuard → 右上角 **+** → **从文件或压缩包创建** → 选「下载」里的 `Loopback.conf`
4. 打开这条隧道（**Loopback**）

> 这条隧道要由 App 自己应答：SideStore 设置里需打开 **EMProxy (WireGuard) Server**。只开 WireGuard 而不开对应 App，回环是不通的。这也是它只能在 App 前台运行时使用的原因。

---

## 第五步：SideStore 登录并完成初始化

1. 确认 WireGuard 的 Loopback 开着，且 SideStore 的 EMProxy 服务在运行
2. 打开 SideStore，用**和 iloader 里完全相同**的那个 Apple ID 登录
3. 进入底部 **My Apps**
4. 点 SideStore 自己右侧的 **「7 DAYS」** 计数器，触发一次刷新，完成初始化
5. 若弹窗问是否撤销旧证书 / 新建证书 → 选 **Yes**（或 Refresh Now）

> 登录报 **80045** 或「数据格式不正确」是常见问题：去 SideStore 设置 → **Anisette Servers** → Refresh Servers → 选 `jkcoxson` → 把 App 从后台彻底划掉再重开（不是切后台，是划掉）。Loopback 全程保持开启。

---

## 第六步：安装汉唐中医

1. 用 iPhone 的 Safari 打开 [Release 页面](https://github.com/jangviktor-web/nihaixia-app/releases/tag/v1.11.35)，下载 `app-1.11.35-8048-unsigned.ipa`
2. 文件会存到「文件」App 的「下载」里
3. 打开 SideStore → **My Apps** → 左上角 **「+」**
4. 选择刚才下载的 IPA，等待签名安装完成
5. 回桌面点开「汉唐中医」

**首次启动如果提示「未受信任的开发者」**，回第三步重新信任一次即可。

**iOS 16 及以上还需要开开发者模式**：

```
设置 → 隐私与安全性 → 开发者模式 → 打开 → 重启 → 重启后点「打开」并输密码
```

---

## 第七步：每 7 天续签（1 分钟）

免费 Apple ID 签出来的证书**只有 7 天有效期**。过期后 App 打不开——但**数据不会丢**，续签后正常打开。

续签流程：

```
① WireGuard 里 Loopback 打开
② 打开 SideStore → My Apps
③ 点顶部「Refresh All」→ 等它跑完
```

SideStore 里每个 App 右侧都有剩余天数，看到变成 7 DAYS 就成功了。

> 想省事可以开「后台 App 刷新」+ 快捷指令自动化，让它每天自动刷一次。不过自动续签不是官方功能，稳定性看运气，手动点一下最可靠。

---

## 常见问题

**Q：装完打不开，提示「无法验证 App」？**
证书没信任，或过期了。回第三步重新信任；如果天数显示为 0，走第七步续签。

**Q：SideStore 登录报 80045 / 数据格式错误？**
换 Anisette 服务器（设置 → Anisette Servers → 选 jkcoxson），然后把 App 从后台划掉重开。Loopback 必须开着。

**Q：iloader 识别不到设备？**
换原装数据线、换 USB 口、重装 iTunes（Windows）、重启电脑和手机。Windows 上一定要装**官网版** iTunes，Microsoft Store 版本有时缺驱动组件。

**Q：装到一半失败？**
保持亮屏、别拔线，重试。网络波动是常见原因，iloader 允许多次重试。

**Q：只能装 3 个 App？**
免费 Apple ID 有 3 个 App 上限。想装更多可以用 LiveContainer（在容器里运行 App，不占名额），教程见 [LiveContainer 仓库](https://github.com/LiveContainer/LiveContainer)。

**Q：汉唐中医的数据会丢吗？**
卸载 App 会丢（数据存在 App 沙盒内）。仅证书过期不会丢，续签后数据还在。**建议定期用 App 内的导出功能备份笔记。**

**Q：会被封号吗？**
用闲置小号签名，主账号不受影响。目前没有大规模封号报告，但苹果的风控策略会变，请自行评估。

**Q：能否给家人装？**
可以装，但**每 7 天要续签**，过期就打不开。给长辈用不现实，除非你愿意每周帮他们操作一次。

---

## 为什么不用其他方式

| 方式 | 结果 |
|:---|:---|
| 直接双击 IPA | iOS 不支持，必须签名 |
| TrollStore（永久签名） | **仅支持 iOS 14.0–16.6.1、16.7 RC、17.0**。iOS 17.0.1 以后永久不支持，新机全部无缘 |
| AltStore | 与 SideStore 同源，但续签必须连电脑 |
| 企业证书分发 | 违规，证书随时被吊销，App 突然打不开 |
| TestFlight / App Store | 需要 Apple Developer Program（¥688/年） |

SideStore 是当前**免费、免越狱、免电脑续签**里最可用的方案，代价就是每 7 天手动点一次。
