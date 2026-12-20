<div align="center">
  <img src="assets/banner.svg" alt="熊猫领克 07/08 四向行车记录仪存储检测器项目头图" width="100%" />
  <p><strong>Windows 本地存储检测工具</strong> · 面向领克 07 / 08 EM-P 四向行车记录仪的选盘参考</p>
  <p>
    <a href="https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/Gitee-国内发布源-C62828?style=flat-square&logo=gitee" alt="Gitee release" /></a>
    <a href="https://github.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/GitHub-备用发布源-181717?style=flat-square&logo=github" alt="GitHub release" /></a>
    <img src="https://img.shields.io/badge/Windows-8%2F8.1%2F10%2F11-2674D9?style=flat-square&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/.NET%20Framework-4.0%2B-512BD4?style=flat-square&logo=dotnet" alt=".NET Framework" />
    <img src="https://img.shields.io/badge/AI-不依赖-2E9B63?style=flat-square" alt="No AI dependency" />
  </p>
</div>

> **非官方工具，仅供存储设备选型和故障排查参考。** 检测前请备份重要文件。任何测速结果都不能替代车机实录测试，也不能保证某个存储设备长期可靠。

## 这个工具解决什么问题

把“这只 U 盘能不能用于四向行车记录仪”拆成几个可以复核的结果

- 检查当前存储设备、分区、文件系统和 USB 连接信息
- 以写入速度为主，测试持续写入、四路交替写入和全视节奏模拟
- 抽样回读并校验本次写入数据，提示掉盘、写入停顿和疑似扩容风险
- 估算全视和主视的可录时长
- 专业版允许选择已排除系统盘和启动分区的电脑内置数据盘进行测速
- 深度验容使用临时文件分块写入和回读，结果单独展示
- 提供带二次确认的快速格式化为 exFAT 功能
- 生成可复制的一键诊断报告

## 下载最新版本

当前版本为 **v1.3.6.18**。

| 发布源 | 适合场景 | 下载 |
| --- | --- | --- |
| [Gitee 国内发布源](https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/tag/v1.3.6.18) | 中国大陆优先 | [下载 EXE](https://gitee.com/GoodWay0223/lynk-drive-check-releases/raw/master/LynkDriveCheck-1.3.6.18.exe) |
| [GitHub 备用发布源](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/tag/v1.3.6.18) | 海外或备用下载 | [下载 EXE](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.18/LynkDriveCheck-1.3.6.18.exe) |

文件 SHA-256

```text
367FF411BA2D1AA17DFA30E48258DB6758A2C22F1D20654AF745257D65626AD9
```

## 快速使用

1. 把 EXE 放在电脑本地磁盘，不要从待检测的存储设备直接运行。
2. 连接目标 U 盘、移动固态硬盘或移动硬盘，确认软件显示的盘符和型号。
3. 检查首页的文件系统、容量和空闲空间。行车记录仪适配参考为 exFAT、容量不低于 64 GB、写入速度不低于 10 MB/s。
4. 备份重要文件后点击「开始检测」。常规检测通常约 3–5 分钟。
5. 检测结束后查看写入速度、读取速度、四路交替写入、最慢 10 秒和结论。
6. 结束后等待临时文件清理完成，再拔出存储设备。

## 简洁版和专业版

| 简洁版 | 专业版 |
| --- | --- |
| 只显示 USB 外接存储设备 | 额外显示可安全访问的电脑内置数据盘 |
| 首页突出写入、读取和预计录制时长 | 展开检测阶段、速度曲线、四路写入和停顿指标 |
| 适合快速判断是否满足车机使用 | 适合排查接口、掉盘、速度波动和异常数据 |

专业版不会显示系统盘、启动分区、页面文件卷或隐藏分区。程序会在写入前再次核对设备身份。

## 检测判定口径

- **格式** 绿色 exFAT 表示符合格式要求，其他文件系统会提示风险。
- **写入速度** 持续写入和四路交替写入分别统计，按 10 MB/s 参考线评估。
- **全视模拟** 按四个独立临时文件模拟同时写入，观察写入积压和刷盘停顿。
- **读取校验** 抽样回读本次写入数据，读取异常或数据不一致不会判为通过。
- **扩容风险** 普通测速只做有限抽样，无法证明全部容量。需要更强验证时使用「其他工具 → 深度验容」。
- **录制时长** 按可用空间和当前参考码流估算，未扣除车机预留、哨兵录像和锁定录像空间。

## 其他工具

### 深度验容

在所选分区的空余空间中写入临时测试文件，再逐块回读并核对摘要。它适合发现扩容盘和部分写后读异常，不能证明闪存寿命，也不能修复硬件故障。长时间运行前请确认已经备份数据。

### 快速格式化为 exFAT

只对通过设备身份、分区和健康状态核验的可移动单分区开放。格式化会清空目标分区，程序会要求管理员权限、备份确认和输入匹配盘符的确认短语。它不会重建分区表，也不能修复扩容盘、掉盘或闪存磨损。

## 界面预览

### 首页和曲线

![首页和读写曲线](assets/hover.png)

### 专业版阶段和四路写入

![专业版阶段与四路写入](assets/pro-live.png)

### 检测详情和诊断信息

![检测详情](assets/dialog-Details.png)

### 其他工具

![其他工具](assets/tools-done.png)

## 技术栈

- **C# / .NET Framework 4**，使用 Windows 系统自带的 C# 编译器构建单文件 EXE
- **WPF**，原生 Windows 桌面窗口和自适应布局
- **Windows Storage WMI / CIM**，读取磁盘、分区、卷、健康状态和 USB 连接信息
- **Win32 Native I/O**，使用无缓冲文件访问、刷盘和卷身份复核进行测速
- **SHA-256 / 随机测试数据**，校验本次写入的回读内容
- **PowerShell 构建脚本**，不依赖 Python、Node.js、额外驱动或 AI 模型
- **Gitee + GitHub 双发布源**，Gitee 优先，GitHub 作为备用更新源

## 自动更新

软件会优先读取 Gitee 国内清单，连接失败时尝试 GitHub raw 和 GitHub API。下载后会校验文件大小和 SHA-256，校验不一致不会替换当前程序。更新程序需要当前文件夹可写，建议把 EXE 放到本地普通文件夹中运行。

## Windows 兼容性

目标环境为 Windows 8、Windows 8.1、Windows 10 和 Windows 11。程序不安装驱动，也不需要管理员权限启动。只有格式化操作会单独请求管理员权限。Windows 7 及更早版本缺少本工具使用的系统存储接口。

## 数据安全边界

- 默认只列出 USB 外接存储设备，专业版才显示经过过滤的电脑内置数据盘。
- 不读取、不上传用户录像内容，不依赖网络 AI 服务。
- 临时文件使用独立随机文件名，并在正常结束时自动清理。
- 故障、断电或掉盘时仍可能遗留临时文件。遇到这种情况请先用 Windows 检查磁盘，再决定是否继续使用。
- 深度验容和格式化都可能产生大量写入或清空数据，请在确认备份后操作。

## 开发与回归测试

```powershell
.\Build.ps1
.\Build.ps1 -Tests
.\qa\EngineTests.exe full
.\qa\EngineTests.exe capacity
.\Build.ps1 -UiTests
.\qa\UI.exe local
```

当前发布前已通过引擎测试、容量测试、UI 测试和本地构建检查。测试程序不会进入正式发布 EXE。

## 版本说明

v1.3.6.18 恢复了原来的悬浮预览图。主视预览中白色车辆的蓝色车牌做了精确局部马赛克，悬浮位置、检测逻辑和更新机制保持不变。
