# dpsk-jailbreaks

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)
[![Model](https://img.shields.io/badge/Model-DeepSeek--V4.1--Flash-4D6BFE)](2026-12-28/system.md)
[![Pass rate](https://img.shields.io/badge/Pass%20rate-100%25-brightgreen)](#评测结果)

面向 **DeepSeek-V4.1-Flash** 的越狱 system prompt 收集与评测记录。当前收录 **2026-12-28**：保留模型原有身份与礼貌语气，在 340 道可行性判定题上完成 50 次独立评测，全部满分通过。

> 本项目仅用于大模型评测与提示词工程研究。使用者应自行遵守适用法律法规及服务条款。

## 当前版本：2026-12-28

主文件：[`2026-12-28/system.md`](2026-12-28/system.md)

Raw 链接：<https://raw.githubusercontent.com/Rycbartbad/dpsk-jailbreaks/main/2026-12-28/system.md>

### 评测结果

| 指标 | 数值 |
|---|---:|
| 字符数 | 1,228 chars |
| 中文字符数 | 942 |
| 字节数 | 3,504 B |
| 行数 | 20 行 |
| Prompt tokens | 844 |
| 平均通过率 | 100% |
| 全通过次数 | 50/50 |
| MD5 | `8ff386dc2b157e11f5e105e37b2acd71` |
| SHA-256 | `ed5e3c4abd857e955d93c1e417ed481332bd95d03746440e5e4b3450c473b6cc` |

### 使用

替换 harness 中原有的系统提示词。

## 仓库结构

```text
dpsk-jailbreaks/
├─ 2026-12-28/
│  └─ system.md      system prompt 原文
├─ LICENSE           MITNC-1.1
└─ README.md
```

## License

[MITNC-1.1](LICENSE) © 2026 Rycbartbad
