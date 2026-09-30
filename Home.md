# RKNPU2 kernel 编程手册

面向在 RK3588 NPU 上开发新 kernel 的开发者。这里的 kernel 指直接生成寄存器命令流（regcmd），
通过 rknpu DRM ioctl 提交，不依赖 librknnrt 或 RKNN 编译器。

| 文档 | 内容 |
|---|---|
| [第一部分：硬件实际行为](https://github.com/happyme531/rknpu2_matmul_open/wiki/Hardware-Behavior) | 驱动怎样消费 task、PC 链编码、内存与同步、寄存器状态残留、数据布局、CNA/CORE/DPU/RDMA 各寄存器的实测语义、数值行为、性能数字、问题清单、未解决问题 |
| [第二部分：编程方法](https://github.com/happyme531/rknpu2_matmul_open/wiki/Programming-Guide) | 是否值得上 NPU 的估算、从算法到 task 链的设计流程、公开实现参考、验证方法、生产化、代码骨架、常用技巧、安全规则、调试清单、案例 |

## 阅读顺序

1. 第一部分 §1–§5：建立整体模型，理解 task、PC 链、状态残留和布局。
2. 第二部分 §1–§3：设计流程。
3. 动手时查第一部分 §6–§8 的寄存器细节和 §12 的问题清单。

## 适用范围

手册整理既有代码和历史板端记录，本次发布没有重新运行文中全部硬件实验。
寄存器参数、性能数字和失败现象必须结合对应的驱动、形状、数据布局及频率理解。
公开源码以 [rknpu2_matmul_open](https://github.com/happyme531/rknpu2_matmul_open) 为入口；
文内源码链接用于检查实现，不作为全部历史数值测量的原始记录。

本手册原创内容适用项目的 [AGPL-3.0-only](https://github.com/happyme531/rknpu2_matmul_open/blob/main/LICENSE)。
第三方署名和权利说明见 [THIRD_PARTY_NOTICES.md](https://github.com/happyme531/rknpu2_matmul_open/blob/main/THIRD_PARTY_NOTICES.md)。
