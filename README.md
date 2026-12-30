# WainEC 车机端流转接单

配对即用、少装 APP：接单手机与车机/通话手机通过 WainEC 流转，平台在元萝卜容器中运行，配合 CP 黑屏插件解决 FLAG_SECURE 黑屏。

## 安装包说明

| 文件 | 名称 | 版本 | 安装位置 |
|---|---|---|---|
| `WainEC.apk` | WainEC 车机端 | 1.5.76-wain (15016) | 车机 / 通话手机 |
| `WainECC.apk` | WainEC 连接器（手机端） | 1.1.15 (1215) | 接单手机 |
| `YLB.apk` | 元萝卜容器 | 1.0.13 (14) | 接单手机 |
| `CPB.apk` | CP 黑屏插件 | 1.1.0 (10) | 接单手机 |
| `DT.apk` | 拨号测试（可选） | 1.0.10 (110) | 接单手机 |

`YLB.apk` 与 `CPB.apk` **必须同时安装**，缺一不可，否则高德系输入乘客手机号等 FLAG_SECURE 页面仍会黑屏。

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
