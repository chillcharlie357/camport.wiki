# 相机连接与协议

首版目标是 Wi-Fi 下的照片浏览和原片导入。PTP 标准层、网络承载和品牌扩展分开处理；支持情况以具体机型与固件的验证结果为准。

## 标准依据

- **PTP**：ISO 15740:2013 定义数码影像设备交换图片的通用协议，包含设备信息、会话、事务、存储和对象操作。ISO 页面显示该版于 2023 年复审确认仍为现行版本。PTP 与操作系统、相机品牌无关，但相机可报告不同的操作码，也可能限制存储卡访问。
- **PTP/IP**：CIPA DC-X005 描述如何将 PTP 通过 TCP/IP 承载，连接包含命令/数据通道和事件通道。公开的 DC-X005 文档标注为 2005 年 tentative draft；这里将其作为协议参考材料，不称为现行 ISO 正式标准。
- **厂商扩展**：Sony、Canon、Nikon 等可在标准 PTP 之上增加私有命令、属性或传输流程。基础 PTP 可共用，厂商特有功能由独立适配器实现。

## 成熟开源实现

- 连接层首选评估 **[libgphoto2](https://github.com/gphoto/libgphoto2)**：LGPL-2.1 授权，具有通用 PTP 核心、PTP/IP 网络传输代码和多品牌相机驱动。上游把 PTP/IP 实现放在 `libgphoto2_port/ptpip`，PTP 相机驱动位于 `camlibs/ptp2`。
- libgphoto2 只能处理已实现或兼容其协议的相机；专有且未逆向的厂商命令仍需相机适配层。
- **平台限制**：上游主要面向 Unix 类系统，并明确没有 Microsoft Windows 平台支持承诺。iOS 有单独的 [GPhoto2Framework](https://github.com/touchbyte/GPhoto2Framework)，该移植只含 PTP/IP、不含 USB，要求应用指定端口和机型且没有自动发现；Android 有第三方 NDK 移植，但不能当作官方维护的 Flutter 插件。
- **CamPort 集成状态**：选定 libgphoto2 作为标准 PTP/PTP-IP 核心的集成目标。当前 App 仍运行仓库内 Dart `PtpIpTransport`，没有声称已由 libgphoto2 驱动。切换前要建立原生桥接并通过 Android、iOS、macOS、Windows 的构建、网络路由、事件通道、流式导入和 Sony 扩展验收；Windows 若无法使用上游库，需要单独的 PTP/IP 传输实现。

## 发现与扫码配网

- 使用 SSDP 发现相机，并根据设备描述和 USN 识别设备；只在用户主动操作时搜索。
- Sony `W1:S:<prefix>:C:<name>:P:<password>:` 二维码转换为相机热点 SSID；同时接受标准 `WIFI:` 格式。
- Android 使用 `WifiNetworkSpecifier` 请求加入相机热点；iOS/macOS 的系统能力有限，无法走同一自动加入流程时提示用户去系统设置连接。
- 二维码中的 Wi-Fi 密码不落盘、不写日志，只用于一次性连接。

## PTP/IP 会话

- 完成命令通道和事件通道握手后再发送 PTP 命令。
- 通用路径按 PTP 会话尝试读取存储；机型需要 Sony 内容传输时，再走 Sony `SDIO_*` 协商。
- 校验 GUID、事务 ID、长度、phase、数据包顺序和 EndData；命令串行执行，断线、超时或关闭时释放排队命令。
- Wi-Fi 预览只读取当前页元数据和可见区域缩略图，不批量拉取原片。

## 相册与原片

- 目录分页读取；通过 ObjectInfo 请求文件名、格式、大小与拍摄时间。
- 仅在需要时调用 `GetThumb`。RAW 原片不送入缩略图解码器。
- 导入前重新读取文件信息并核对版本和长度；成功验证后才将临时文件发布为最终文件。
- Sony 分块传输根据相机实际报告的操作码选择；没有可靠范围读取时从头传输。

## 扩展方式

- `CameraSession` / `CameraSessionRegistry` 隔离相机品牌适配。
- 通用 PTP 操作通过标准 PTP 引擎实现；Sony SDIO 等品牌命令留在 Sony 适配器。
- Nikon、Canon 等设备先核对协议、发现/配网和媒体访问能力，再实现单独适配器；不依据“支持 PTP”直接承诺完整兼容。

## 参考资料

- [ISO 15740:2013](https://www.iso.org/standard/63602.html)
- [CIPA DC-X005 PTP-IP](https://cipa.jp/std/documents/e/DC-X005.pdf)
- [libgphoto2 项目与平台说明](https://github.com/gphoto/libgphoto2)
- [libgphoto2 PTP/IP 驱动说明](https://github.com/gphoto/libgphoto2/blob/master/camlibs/ptp2/README.ptp2)
- [libgphoto2 PTP 操作码及 Sony SDIO 扩展](https://github.com/gphoto/libgphoto2/blob/master/camlibs/ptp2/ptp.h)
- [iOS GPhoto2Framework](https://github.com/touchbyte/GPhoto2Framework)
