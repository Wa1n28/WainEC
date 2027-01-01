# WainEC 车机端流转接单

配对即用、少装 APP：接单手机与车机/通话手机通过 WainEC 流转，平台在元萝卜容器中运行，配合 CP 黑屏插件解决 FLAG_SECURE 黑屏。

## 安装包说明

| 文件 | 名称 | 版本 | 安装位置 |
|---|---|---|---|
| `WainEC.apk` | WainEC 车机端 | 1.5.81-wain (15021) | 车机 / 通话手机 |
| `WainECC.apk` | WainEC 连接器（手机端，内置元萝卜 + 兼 CP 黑屏插件 + 图库） | 1.1.22 (1222) | 接单手机 |
| `YLB.apk` | 元萝卜容器（旧版，已整合进 ECC，无需单独安装） | 1.0.13 (14) | — |
| `CPB.apk` | CP 黑屏插件（旧版，已并入 ECC） | 1.1.0 (10) | — |
| `DT.apk` | 拨号测试（可选） | 1.0.10 (110) | 接单手机 |

手机端只需装 `WainECC.apk` 一个：元萝卜已内置（桌面不显示图标，从 ECC 首页「元萝卜」行安装/启动；长按「元萝卜」行可覆盖重装/更新，保留容器内已克隆应用），CP 黑屏插件已并入 ECC。在元萝卜里「配置 → 克隆安装本地应用」时选 **ECC**（替代原 CPB）+ 火箭出行/AA 出行等 APP，再长按创建桌面快捷方式（若创建失败：ECC 首页「元萝卜」行尾点 **权限** → 把「桌面快捷方式」设为**始终允许**）。内置元萝卜为 1.0.13w（去桌面入口 + 修复改包后 6 秒被杀）。ECC 同时作为黑屏插件（原 CPB）：装进元萝卜克隆后自动注入被克隆 App，去掉 FLAG_SECURE 防录屏（拨号测试「SECURE 屏测试」不再黑屏）。ECC 同时作为黑屏插件（原 CPB）：装进元萝卜克隆后自动注入被克隆 App，去掉 FLAG_SECURE 防录屏（拨号测试「SECURE 屏测试」不再黑屏）。

ECC 首页「图库（EC 截图）」只管理 `/sdcard/DCIM/WainEC` 的 EC 截图：固定 4 列、打开时自动刷新（车机新截图约 1 秒内出现）、长按或点「选择」进入多选批量删除；全屏可左右滑翻页、下滑关闭返回、删除、分享；打开图片自动识别文字（约 1 秒）→ 直接点图上那一行文字即复制该行（可点范围已放大，相邻行取离手指最近的一行），复制后该行变蓝并提示，另有「复制全部」；不弹列表、不用滚动。

## 使用口径

- 平台只从桌面的元萝卜快捷方式启动，不要在 WainEC 应用列表里点元萝卜；应用列表只流转真机本体 App。
- 流转窗「房子」= 转回镜像并保留页面；「叉」= 销毁该流转页面。
- 拨号分「不接手」（仅把拨号器挪回主屏）与「接手」（抓号、复制、0 秒呼出记录）两条链路，可在车机端设置。
- 同一分身被顶成浮动窗后，要操作它请直接点浮动窗占回槽位，不要在主屏再点同名快捷方式。

## 直接下载（免翻墙）

- https://gh-proxy.com/https://raw.githubusercontent.com/Wa1n28/WainEC/main/WainEC.apk
- https://gh-proxy.com/https://raw.githubusercontent.com/Wa1n28/WainEC/main/WainECC.apk
- https://gh-proxy.com/https://raw.githubusercontent.com/Wa1n28/WainEC/main/YLB.apk
- https://gh-proxy.com/https://raw.githubusercontent.com/Wa1n28/WainEC/main/CPB.apk
- https://gh-proxy.com/https://raw.githubusercontent.com/Wa1n28/WainEC/main/DT.apk

原始直链 `https://raw.githubusercontent.com/Wa1n28/WainEC/main/...` 国内需代理，上面镜像已实测可直连。
