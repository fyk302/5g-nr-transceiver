# 5G NR Transceiver Implementation in C++ and USRP

A hands-on learning and engineering project to implement an NR-oriented CP-OFDM physical-layer transceiver in C++, validate the algorithms against 3GPP specifications, and progressively integrate GNU Radio, UHD, and USRP N321 hardware.

这是一个从 C++ 基础到无线通信物理层工程实现的学习项目，与 [5G NR 协议学习仓库](https://github.com/fyk302/5g-nr-learning) 相互独立。

## Toolchain

- Windows / WSL2 Ubuntu 24.04
- C++17, G++, CMake, GDB, VS Code
- GNU Radio and UHD
- MATLAB for algorithm reference and validation
- USRP N321 (planned hardware integration)

## Learning log

| Day | Topic | Status |
|---|---|---|
| [01](notes/Day01-NR-Numerology.md) | NR numerology, CP timing, RB/RE and C++ fundamentals | Completed |
| [02](notes/Day02-Resource-Grid-and-Modulation.md) | Resource grid, FFT-bin mapping, NR QPSK/16QAM/64QAM | Completed |
| 03 | FFT/IFFT, CP insertion, slot IQ waveform and PAPR | In progress |

## Implementation roadmap

- Numerology and resource mapping
- Modulation/demodulation and OFDM transmitter/receiver
- AWGN and multipath channel simulation; BER/BLER validation
- Synchronization, channel estimation, equalization
- NR physical signals, channel coding and rate matching
- GNU Radio/UHD integration and USRP N321 controlled hardware experiments

## Baseline configuration

15 kHz SCS, 512-point FFT, 25 RB, 300 active subcarriers, normal CP, 14 symbols per slot and 7.68 MS/s sample rate. Initial experiments use a single-layer, idealized resource grid.

## Scope

The learning exercises are not a complete 3GPP-compliant gNB or UE. Early data-only waveform experiments omit pilots, control channels, channel coding and RF calibration. The repository currently contains learning logs; implementation files and reproducible experiment outputs can be added as the project progresses.

Reference: 3GPP TS 38.211 and TS 38.104 for numerology and physical-layer mapping.
