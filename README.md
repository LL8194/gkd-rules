# GKD 规则（自用）

自用订阅，不保证通用性。入口：

https://raw.githubusercontent.com/LL8194/gkd-rules/main/gkd.json5

拉不动就在前面拼 `https://ghfast.top/` 或 `https://gh-proxy.com/`；别用 `ghproxy.net`，有缓存会返回旧版。

规则内容：

- 安全中心：USB 安装弹窗自动点「继续安装」（等于自动同意安装，介意就关掉这组）
- 钉钉：开屏「跳过」、首页横幅推广卡关闭
- 影梭：忽略更新、启动页点「进入应用」
- 微信：小程序开屏「跳过」（文字节点在，但不可点，点坐标中心）
- 菜鸟 / 携程旅行 / 智行火车票 / 铁路12306 / 百度地图 / SKG健康：开屏「跳过」

开屏统一用 `[text*="跳过"][text.length<10]` 点中心，启动后 20 秒内点一次就停。
菜鸟的开屏「跳过」是美数 SDK 自绘 View（节点无文字，id=`ms_skipView`，位置随机在四个角），
按 id 点，另留一条尺寸兜底（(宽高 <260 的无文字小节点) + 页面存在 `[vid="video_cov"]`）。

环境：Xiaomi 17 / HyperOS 4.0.6 / GKD 1.13.2。
