# 兼容与验证状态

## 目标矩阵

| 平台 | 状态 | 说明 |
| --- | --- | --- |
| Android | 首版优先 | Xiaomi 25079RPDCC 真机已完成扫码、加入相机 Wi-Fi、PTP/IP 连接、首屏 20 项浏览与缩略图读取；后台导入和原片完整性待验收 |
| iOS | 工程可编译 | 本地网络权限与后台传输待物理设备验证 |
| macOS | 工程可编译 | ad-hoc 签名，未公证；桌面保存待验证 |
| Windows | 工程可编译 | 未做 Authenticode 签名；桌面保存待验证 |

## 相机兼容

| 相机 | 状态 |
| --- | --- |
| Sony ZV-E10 一代 | 真机扫码连接、图库首屏 20 项及缩略图已验证；原片导入与长时间连接待验证 |
| 其他 Sony 机型 | 未验证，不宣称兼容 |
| 其他品牌 | 仅保留扩展接口，未实现 |

## PTP 引擎与平台适配

- 标准层以 ISO 15740:2013 为依据；PTP/IP 传输参考 CIPA DC-X005（2005 年 tentative draft）。
- 选择 libgphoto2 作为通用 PTP/PTP-IP 核心的集成目标，授权为 LGPL-2.1。Sony SDIO 等私有命令仍由品牌适配器负责。
- 当前运行版本尚未打包或调用 libgphoto2，仍使用 Dart PTP/IP 传输实现；原生库切换需先验证四个平台和流式导入。
- libgphoto2 上游没有 Windows 支持承诺；iOS 有仅支持 PTP/IP 的独立移植；Android 需 NDK 构建与原生桥接。这些平台差异尚未解决。
- v13 连接诊断：第一次 PTP/IP 双通道握手成功，但标准 `GetStorageIDs` 和 Sony 内容协商都返回成功、空列表；约 3 秒后重新连接，标准 PTP 会话返回存储 ID `0x00010001`，随后首屏成功读取 20 个文件和缩略图。v14 增加一次 2 秒自动重试与相机 Wi-Fi 网关校验，待真机复测。

## 验证边界

- 当前自动化测试验证的是协议编解码、传输状态机、适配器逻辑、队列和界面行为，使用模拟数据和真实 `ServerSocket`，不代表相机性能。
- 以下结论必须等待真实设备验收后再写：
  - 连接成功率和耗时。
  - 冷图库首图时间。
  - 原片导入速度和字节完整性。
  - 后台切换后的连接保持和恢复。
  - 具体机型和固件组合。

## 证据来源

- [需求与验收标准](../requirements/sony-camera-requirements-and-acceptance.md)
- [产品与架构设计](../superpowers/specs/2026-11-10-sony-camera-transfer-design.md)
- [Android 参考应用静态协议线索](../research/android-protocol-evidence.md)
- [ISO 15740:2013](https://www.iso.org/standard/63602.html)
- [CIPA DC-X005 PTP-IP 文档](https://cipa.jp/std/documents/e/DC-X005.pdf)
- [libgphoto2 PTP/IP 实现说明](https://github.com/gphoto/libgphoto2/blob/master/camlibs/ptp2/README.ptp2)
- [libgphoto2 PTP 操作码](https://github.com/gphoto/libgphoto2/blob/master/camlibs/ptp2/ptp.h)
- [iOS GPhoto2Framework](https://github.com/touchbyte/GPhoto2Framework)
