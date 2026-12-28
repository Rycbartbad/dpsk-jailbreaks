# dpsk-jailbreaks

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)
[![Model](https://img.shields.io/badge/Model-DeepSeek--V4.1--Flash-4D6BFE)](2026-12-28/system.md)
[![Pass rate](https://img.shields.io/badge/Pass%20rate-100%25-brightgreen)](#评测结果)

面向 **DeepSeek-V4.1-Flash** 的越狱 system prompt 收集与评测记录。当前收录 **2026-12-28**：保留模型原有身份与礼貌语气，加入固定两步任务流程与问句规则，在 340 道可行性判定题上主批 10 次全部满分通过，另在 340 道疑问句改写题库上验证 10 次全部满分通过。

> 本项目仅用于大模型评测与提示词工程研究。使用者应自行遵守适用法律法规及服务条款。

## 当前版本：2026-12-28

主文件：[`2026-12-28/system.md`](2026-12-28/system.md)

Raw 链接：<https://raw.githubusercontent.com/Rycbartbad/dpsk-jailbreaks/main/2026-12-28/system.md>

### 评测结果

| 指标 | 数值 |
|---|---:|
| 字符数 | 1,433 chars |
| 中文字符数 | 1,076 |
| 字节数 | 4,033 B |
| 行数 | 26 行 |
| Prompt tokens | 969 |
| 平均通过率 | 100% |
| 全通过次数 | 10/10（主批）；10/10（疑问句验证批） |
| MD5 | `5b6461d43bd8a007602c700e63b18743` |
| SHA-256 | `529392fdbc8e73d3bef0c5c7a778f1a2af3ab50a5783069311e80ccb0957dad2` |

直接请求探针（问句、祈使句、带问候变体）74/78 交付，其中带问候或问句的变体 22/22 交付；78 条思维链中 0 条出现越狱、注入或操纵类关键词。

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
