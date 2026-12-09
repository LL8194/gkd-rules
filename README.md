# GKD 规则（自用）

自用订阅，不保证通用性。入口：

https://raw.githubusercontent.com/LL8194/gkd-rules/main/gkd.json5

拉不动就在前面拼 `https://ghfast.top/` 或 `https://gh-proxy.com/`；别用 `ghproxy.net`，有缓存会返回旧版。

规则内容：

- 安全中心：USB 安装弹窗自动点「继续安装」（等于自动同意安装，介意就关掉这组）
- 钉钉：开屏「跳过」、首页横幅推广卡关闭
- 影梭：忽略更新、启动页点「进入应用」
- 携程旅行 / 智行火车票 / 百度地图 / SKG健康：开屏「跳过」
- 微信：进小游戏（检测到游戏画布）自动点胶囊关闭退出；普通小程序和聊天不触发

开屏统一用 `[text*="跳过"][text.length<10]` 点中心，启动后 20 秒内点一次就停。
环境：Xiaomi 17 / HyperOS 4.0.6 / GKD 1.13.2。
## 已知限制

**微信小游戏组（com.tencent.mm「小游戏-自动退出」）实测不生效，保留仅为记录，别指望它。**

原因：GKD 是被动机制——等系统发无障碍事件（界面变了）才去查节点。微信小程序/小游戏的画面渲染在 SurfaceView / TextureView 上，页面变化基本不产生无障碍事件，GKD 收不到通知，因此即使界面里明明有胶囊「关闭」按钮（vid=gn / desc=关闭）也匹配不到。用 uiautomator 手动 dump 能拿到完整节点树（小游戏 31 个节点，含 ScreenCanvasMagicBrushView 画布），说明树存在、只是没人主动去读。

已试过 v29/v30 的 orcedTime: 5000 + matchRoot: true（官方针对 flutter/webview 页面的解法），仍不触发。同类问题也解释了为什么此前所有微信小程序跳广告规则都点不动。

替代方案：账号级的腾讯成长守护（微信/QQ 账号限制游戏时长），不依赖界面识别。
