# Day 01 — NR Numerology 与 C++ 开发环境

- 学习日期：2026-12-18–2026-12-20
- 状态：通过阶段考核
- 目标：从零开始用 C++ 实现 NR CP-OFDM 数字基带，为 USRP N321 实验做准备。

## 开发环境

Windows + WSL2 Ubuntu 24.04、VS Code Remote WSL、G++、CMake、Git、GDB、GNU Radio、UHD。

完成了环境安装、Hello World 编译运行，以及 VS Code 连接 WSL。排查了将 C++ 源文件交给 gcc 导致的链接错误（应使用 g++）。USRP 实际硬件联调尚未开始。

## 理论与实现

参考：3GPP TS 38.211 §4.2、§4.3、§5.3.1；TS 38.104 传输带宽配置。

| 参数 | 数值 |
|---|---:|
| Numerology μ | 0 |
| SCS | 15 kHz |
| FFT | 512 |
| RB | 25 |
| 每 RB 子载波 | 12 |
| 有效子载波 | 300 |
| 每 Slot OFDM 符号 | 14 |
| 采样率 | 7.68 MS/s |
| 有效资源带宽 | 4.5 MHz |
| 普通/较长 CP | 36/40 samples |
| 较长 CP 位置（0-based） | 0、7 |
| Slot 总采样点 | 7680 |
| Slot 时长 | 1 ms |
| 每 Slot 总 RE | 4200 |

关键关系：Fs = NFFT × SCS，Tu = 1/SCS，RE = 25 × 12 × 14。
仅考虑理想全数据 RE、无编码和控制开销时，QPSK 为 8400 bit/slot、8.4 Mbit/s、1.8667 bit/s/Hz（按有效资源带宽计算）。

## C++ 学习

- int、double、变量、常量、cout 输出与单位转换。
- 整数除法先截断；double 接收整数除法结果不会恢复小数。
- const 与 constexpr：前者初始化后不可修改，后者要求常量表达式初始化。
- 0-based 数组索引、for、if、逻辑或、累加、static_cast<double>。
- 编译运行：`g++ day01.cpp -o day01`，随后 `./day01`。

## 考核与纠错

- FFT 从 512 增至 1024 时，采样率翻倍，固定 SCS 下有效符号时长不变；固定 RB 时比特率不变。
- CP 样点数随采样率翻倍而翻倍，物理 CP 时长不变。
- 全部采用 36 点 CP 时，Slot 只有 7672 点，不满足当前 1 ms 时序。
- 比特率单位是 bit/s；频谱效率单位是 bit/s/Hz。
- 30 kHz SCS 下 Slot 为 0.5 ms；固定 NFFT=512 时，每 Slot 的较长 CP 为 44 点（索引 0），普通 CP 为 36 点。不能直接复用 μ=0 的 CP 位置，但 Slot 总采样点仍为 7680。

## 下一步
构建二维 Resource Grid、调制及 FFT bin 映射。
