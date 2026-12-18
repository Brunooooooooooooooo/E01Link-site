# E01Link 文档

!> **E01Link 是安装在车机上的软件，不是手机应用。** 它需要安装到搭载 E01 车机的车机上，不能安装到手机上使用。
!> **手机本身还要支持 HiCar。** E01Link 是车机一端的 HiCar 接收端，手机必须自带 HiCar 功能才能连接；不支持 HiCar 的手机无法通过本应用使用 HiCar。

E01Link 让搭载 **E01 车机**的吉利、领克等车型使用华为 **HiCar**：把手机的画面投到车机屏幕上，支持**无线**和**有线**两种连接方式。

![E01Link 主页](assets/home.jpg)

- **最新正式版**：0.4.2（2026 年 12 月 17 日）
- **项目主页**：[官网](https://brunooooooooooooooo.github.io/E01Link-site/) · [代码仓库](https://github.com/Brunooooooooooooooo/OpenHC-E01)
- **下载**：[夸克网盘下载](https://pan.quark.cn/s/7a8a4a3ab028)

## 常见问题的第一条

**问：能把 E01Link 装到手机上，用它让不支持 HiCar 的手机连上 HiCar 吗？**

不能。E01Link 运行在车机上，作用是让车机能够接收 HiCar；手机一侧的 HiCar 功能需要手机系统自带。手机不支持 HiCar 时，安装本应用也无法使用 HiCar。

更多问题见[常见问题（按现象查）](faq/questions.md)。

## 从哪里开始

| 你是谁 | 建议先看 |
|---|---|
| 刚装上，想尽快用起来 | [安装与第一次使用](guide/start.md) → [无线连接](guide/wireless.md) |
| 想知道 E01Link 能做什么 | [功能介绍](guide/features.md) |
| 想上车后不用操作、自动连接 | [自动连接的四种状态](guide/auto-connect.md) |
| 遇到了问题 | [常见问题（按现象查）](faq/questions.md) → [已知问题](faq/known-issues.md) |
| 想反馈问题 | [反馈问题：导出日志到 U 盘](faq/report.md) |
| 想了解项目做到了哪一步 | [进度与版本记录](project/progress.md) |

## 三句话了解 E01Link

1. **认的是 E01 这块车机。** 它不是通用版，适用于吉利 ICON 2020 等搭载亿咖通 E01 车机的车型；其他车型需要自行测试，详见[车型与适配情况](project/cars.md)。
2. **无线 HiCar 需要切换车机的蓝牙。** 第一次连接时车机会提示「无线投屏正在准备中」，大约半分钟；同一次开机内再连接不用重新切换。
3. **安装前请先读[风险声明](project/risk.md)。** 本项目会借助车机的预留通道改动车机的部分软件设置。

?> 文档里的界面截图和名称以 **0.4.2 正式版** 为准。测试版的界面可能略有不同。
