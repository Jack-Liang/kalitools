![](https://socialify.git.ci/Jack-Liang/kalitools/image?description=1&descriptionEditable=Kali%20Linux%E5%B7%A5%E5%85%B7%E6%96%87%E6%A1%A3%E7%BF%BB%E8%AF%91%E8%AE%A1%E5%88%92&font=Bitter&forks=1&issues=1&pattern=Circuit%20Board&stargazers=1&theme=Light)

# Kali Linux 工具文档中文翻译（KTTV）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![在线阅读](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-jack--liang.github.io%2Fkalitools-2ea44f)](https://jack-liang.github.io/kalitools/)
[![翻译进度](https://img.shields.io/badge/%E5%B7%B2%E7%BF%BB%E8%AF%91-89%2F304-blue)](Kali工具清单.md)

> **📖 在线阅读：[jack-liang.github.io/kalitools](https://jack-liang.github.io/kalitools/)**

Kali Tools Translate Volunteers（简称 KTTV）是一个公益翻译项目，2017 年由志愿者发起，目标是把 Kali Linux 官方工具说明文档翻译成中文，降低中文读者接触 Kali 的门槛。

## 项目状态

- 11 个分类、304 个工具条目，**89 篇已完成翻译**（进度见下表）
- 译文对应 **2017 年前后的 Kali 工具列表**。此后 Kali 官方重构了工具站（`tools.kali.org` → [www.kali.org/tools](https://www.kali.org/tools/)），部分工具（如 Miranda、ntop、snmp-check）的官方页面已下线。译文作为历史快照保留，命令行输出可能与当前版本不同，请以官方文档为准
- 仓库处于**维护模式**：修链接、校对译文、补充新工具翻译仍然欢迎 PR。**工具安装和使用问题**不属于翻译范畴，请到 [Kali 官方论坛](https://forums.kali.org/) 或 [Kali 文档](https://www.kali.org/docs/) 提问

## 翻译进度

| 分类 | 已翻译 / 列出 | 分类页 |
|:---|:---:|:---:|
| 信息收集 Information Gathering | 50 / 59 | [浏览](Information%20Gathering/list.md) |
| 漏洞分析 Vulnerability Analysis | 9 / 34 | [浏览](Vulnerability%20Analysis/list.md) |
| 漏洞利用 Exploitation Tools | 2 / 18 | [浏览](Exploitation%20Tools/list.md) |
| 无线攻击 Wireless Attacks | 2 / 34 | [浏览](Wireless%20Attacks/list.md) |
| 数字取证 Forensics Tools | 2 / 23 | [浏览](Forensics%20Tools/list.md) |
| Web 应用 Web Applications | 5 / 41 | [浏览](Web%20Applications/list.md) |
| 嗅探欺骗 Sniffing & Spoofing | 6 / 32 | [浏览](Sniffing-Spoofing/list.md) |
| 密码攻击 Password Attacks | 5 / 37 | [浏览](Password%20Attacks/list.md) |
| 硬件破解 Hardware Hacking | 6 / 6 | [浏览](Hardware%20Hacking/list.md) |
| 逆向工程 Reverse Engineering | 1 / 11 | [浏览](Reverse-Engineering/list.md) |
| 报告工具 Reporting Tools | 1 / 9 | [浏览](Reporting%20Tools/list.md) |

完整工具清单（含全部待翻译项）：[Kali工具清单.md](Kali工具清单.md)。另有 **Stress Testing**、**Maintaining Access** 两个分类尚无任何译文，仅列在总索引中。

每个分类目录下的 `list.md` 是该分类的索引：**带链接的已翻译，纯文本的待翻译**。

## 如何参与翻译

1. 从任一分类的 `list.md` 中挑一个未翻译的工具
2. 参照已翻译页面的结构：工具说明 → 包含的工具 → 使用示例 → 译者署名
3. 新建 `<分类>/<工具名>.md`，并在该分类的 `list.md` 和 [Kali工具清单.md](Kali工具清单.md) 中补上链接
4. 提交 PR

翻译规范见 [CONTRIBUTING.md](CONTRIBUTING.md)，Markdown 语法速查见 [Markdown使用说明.md](Markdown使用说明.md)。

贡献者名单：[志愿者名单.md](志愿者名单.md)

## 仓库结构

```
kalitools/
├── Kali工具清单.md          # 全部 11 个分类的总索引
├── Information Gathering/   # 每个分类一个目录
│   ├── list.md              #   分类索引（已翻译带链接）
│   └── Nmap.md ...          #   单个工具的译文
├── Vulnerability Analysis/
├── Exploitation Tools/
├── Wireless Attacks/
├── Forensics Tools/
├── Web Applications/
├── Sniffing-Spoofing/
├── Password Attacks/
├── Hardware Hacking/
├── Reverse-Engineering/
├── Reporting Tools/
├── CONTRIBUTING.md          # 翻译规范
└── 志愿者名单.md
```

## 联系

QQ 群：146478946

---

## English

**Kali Linux tool documentation, translated into Chinese by volunteers.**

KTTV (Kali Tools Translate Volunteers) is a community translation project started in 2017. Of 304 listed tools across 11 categories, 89 have been translated. The translations reflect the Kali tool list circa 2017 and are kept as a historical snapshot — some tools have since been removed from Kali and command output may differ from current versions.

**Read online:** https://jack-liang.github.io/kalitools/

The repository is in maintenance mode: link fixes, proofreading and new translations are welcome via PR (see [CONTRIBUTING.md](CONTRIBUTING.md)). For questions about installing or using Kali itself, please use the [Kali forums](https://forums.kali.org/) or [official docs](https://www.kali.org/docs/).

License: [MIT](LICENSE)
