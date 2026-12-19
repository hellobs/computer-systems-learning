# computer-systems-learning

《计算机组成与体系结构 II》课程实验资料。Proteus 8.6 SP2，Multisim 14。

## 目录

### exp1 总线和寄存器

- `exp1/1.pdsprj`：Proteus 工程
- `exp1/成品.pdf`：完整电路原理图
- `exp1/成品.svg`：原理图矢量版
- `exp1/实验一原理图.pdf`：讲义参考原理图

### exp2 串行及并行加法器

- `exp2/exp2.pdsprj`：Proteus 工程，行波进位与先行进位加法器，含减法与溢出检测
- `exp2/exp2图.pdf`：完整电路原理图

### exp3 运算器、存储器及数据通路

- `exp3/3.pdsprj`：Proteus 工程，两片 74181 级联成 8 位 ALU，6116 RAM 与 2764 ROM
- `exp3/3.pdf`：实验讲义
- `exp3/实验三原理图.pdf`：讲义参考原理图
- `exp3/Debug.HEX`：2764 的 ROM 镜像，内容为 AA FF 55 01 A5 53
- `exp3/Program.asm`、`exp3/newrom.asm`：ROM 镜像源码

### digital-logic 数字逻辑

- `digital-logic/与门.ms14`：与门原理图，Multisim 14
- `digital-logic/同或.ms14`：同或门原理图，Multisim 14

## 打开

用 Proteus 8.6 SP2 打开对应实验的 `.pdsprj`，按 F12 启动仿真。

实验三需先双击 U9（2764），在 Image File 中加载 `Debug.HEX`，否则 ROM 无数据。

## 说明

实验报告不入库。`.pdsbak` 与 `.workspace` 等临时文件由 `.gitignore` 排除。
