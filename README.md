# MOZI 硬件与机械结构

中文 | [English](README.en.md)

[MOZI 产品官网](https://www.zhibanpanda.com/mozi) · [智伴熊猫公司官网](https://www.zhibanpanda.com/) · [ZhibanpandaRobot GitHub](https://github.com/ZhibanpandaRobot)

[中文文档索引](docs/zh/索引.md) · [English documentation](docs/en/index.md)

## 关于 MOZI

MOZI（墨子）是智伴熊猫推出的桌面级双足人形机器人开发平台，面向机器人教学、创客实践和运动控制研究。

<p>
  <img src="docs/media/mozi_pose_1.jpg" alt="MOZI 产品照：姿态一" width="32%">
  <img src="docs/media/mozi_pose_2.jpg" alt="MOZI 产品照：姿态二" width="32%">
  <img src="docs/media/mozi_pose_3.jpg" alt="MOZI 产品照：姿态三" width="32%">
</p>

本仓库收集 MOZI 双足机器人的结构件 3D 打印文件，以及整机装配、硬件接线和上电资料。硬件上电指南适用于 **Arduino UNO Q + MOZI V3.0 舵机转接板**，包含 19 个舵机及 15 cm 线束方案。使用前请核对零件、硬件和手册的适用版本；手册版本号不一定代表整机硬件版本，不要假定不同版本相互兼容。

### 实机演示

| 行走 | 起身 |
| :---: | :---: |
| ![行走](docs/media/mozi_walk.gif) | ![起身](docs/media/mozi_standup.gif) |
| MOZI 行走演示 | MOZI 从地面起身 |

| 快跑 | 立定跳远 |
| :---: | :---: |
| <img src="docs/media/mozi_run.gif" alt="快跑" width="270"> | <img src="docs/media/mozi_long_jump.gif" alt="立定跳远" width="270"> |
| MOZI 快跑演示 | MOZI 从静止位置向前跳跃 |

| 侧翻 | 后空翻 |
| :---: | :---: |
| <img src="docs/media/mozi_side_flip.gif" alt="侧翻" width="270"> | <img src="docs/media/mozi_backflip.gif" alt="后空翻" width="270"> |
| MOZI 侧翻演示 | MOZI 后空翻演示 |

| 吊单杠 | 踢腿 |
| :---: | :---: |
| <img src="docs/media/mozi_bar_hang.gif" alt="吊单杠" width="270"> | <img src="docs/media/mozi_leg_kick.gif" alt="踢腿" width="270"> |
| MOZI 悬挂在单杠上 | MOZI 踢腿演示 |

产品照片和动图的来源与使用范围见[资产来源与权利说明](THIRD_PARTY_NOTICES.md)。更多动作见 [MOZI 产品页](https://www.zhibanpanda.com/mozi)。

## 从这里开始

> **安装前必读：** 请务必仔细阅读 [MOZI Runtime Wiki](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki) 中的全部内容。

1. 阅读[打印指南](model/打印指南.md)，根据打印机尺寸与材料选择 3MF 项目或自行排布 STL 文件。
2. **机械装配前**，请对照 [MOZI Runtime Wiki](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki) 中的操作流程，逐项确认系统镜像已烧录、各舵机的编号已正确设置，其他准备工作也已完成。
3. 参考[整机装机指导手册](assemble/墨子机器人v1.0_装机指导手册.pdf)准备零件、舵机和工具，并按图示进行机械装配；使用前须确认其与手中结构件和硬件的兼容性。
4. 阅读 [V3.0 硬件装配与上电指南](assemble/MOZI_硬件_V3.0装配与上电指南.pdf)，核对配件、接线、上电检查及充电说明。上电前逐项检查，首次上电时稳固支撑机器人并使双脚离地。
5. 仿真和强化学习相关资料参见配套项目 [mozi_rl](https://github.com/ZhibanpandaRobot/mozi_rl)。该项目使用的模型版本可能不同，请先核对兼容性。

## 仓库内容

| 路径 | 内容 |
| --- | --- |
| [`model/`](model/) | 20 个 STL 零件文件（含标零工装）、2 个 3MF 打印项目及打印说明 |
| [`assemble/`](assemble/) | 整机装机指导手册和 V3.0 硬件装配与上电指南 PDF |
| [`docs/`](docs/) | 中英文文档索引与 README 使用的产品照片、实机动图 |

### 装配文档

目前仅提供中文版装配文档，英文版将在后续补充。

| 文档 | 内容与适用范围 |
| --- | --- |
| [墨子机器人 v1.0 装机指导手册](assemble/墨子机器人v1.0_装机指导手册.pdf) | 整机机械装配作业指导，包含舵机准备、零件安装和整机检查；手册文件名标注 v1.0，具体硬件兼容性需确认 |
| [在线组装指导视频](https://www.bilibili.com/video/BV1nqCazJExA/?share_source=copy_web&vd_source=abc19830a401031f8a6c417236d9198e) | Bilibili 在线机械组装演示 |
| [MOZI 硬件 V3.0 装配与上电指南](assemble/MOZI_硬件_V3.0装配与上电指南.pdf) | V3.0 舵机转接板接线、上电检查、首次开机和充电 |

> 装机指导手册页面标有“Confidential”。公开发布前须由权利人确认该文件及其内容可公开分发，详见[资产来源与权利说明](THIRD_PARTY_NOTICES.md)。

文件名中的 `X2` 表示整机需要打印两个该零件。`MOZI_PLATE_2-DISK.3mf` 是分两盘的异料支撑项目；`MOZI_PLATE_ALL.3mf` 是单盘同料支撑项目。预排版项目参考 H2C、打印区域 325 × 320 × 320 mm³；其他机型请检查兼容性、切片参数和摆放。小尺寸打印机可自行排布 STL，打印方向与参数可参考 3MF 项目。材料和打印方案详见[打印指南](model/打印指南.md)。

## 接线与安全

完整的接口图、舵机 ID 和连接顺序请以 [V3.0 指南](assemble/MOZI_硬件_V3.0装配与上电指南.pdf)为准，不要仅凭插头尺寸或线色判断接口。所有线束插拔前，必须关机并拔掉电池包和所有 USB 线。首次上电时确保机器人稳固、双脚离地，手指远离关节。

## 参与和许可

欢迎通过 Issue 反馈问题或提交改进；提交前请阅读[贡献指南](CONTRIBUTING.md)和[安全政策](SECURITY.md)。

- **原创 3D 模型仅限非商业使用。** 未经权利人事先书面授权，不得销售模型、商业生产、付费代打或销售打印件及整机套件。 详见[原创 3D 模型许可](model/LICENSE.md)。
- **原创文档**继续采用 [GNU GPL v3.0](LICENSES/GPL-3.0.txt)。完整适用范围见[根目录许可声明](LICENSE)；第三方内容和权属待确认的资产见[资产来源与权利说明](THIRD_PARTY_NOTICES.md)。
