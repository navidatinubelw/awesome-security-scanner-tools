# Awesome 开源安全扫描器导航

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内用户的漏洞扫描、资产测绘与安全检测开源工具导航。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连 AI 大模型 API 中转站，OpenAI 兼容 + Anthropic `/v1/messages`，一个 API Key 调 35 个模型（GPT / Claude / DeepSeek / Kimi / GLM / Grok / MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新用户注册赠 ¥0.5 体验额度（250,000 quota）**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 信息收集 / 侦察

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| naabu | 端口扫描 | [github.com/projectdiscovery/naabu](https://github.com/projectdiscovery/naabu) |
| dnsx | DNS 工具集 | [github.com/projectdiscovery/dnsx](https://github.com/projectdiscovery/dnsx) |
| gitleaks | 敏感信息泄露检测 | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| TruffleHog | 密钥与凭据扫描 | [github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) |
| Nmap | 端口与服务探测 | [github.com/nmap/nmap](https://github.com/nmap/nmap) |
| subfinder | 子域名枚举 | [github.com/projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) |

## Web 漏洞扫描与利用

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| jwt_tool | JWT 安全测试 | [github.com/ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) |
| nikto | Web 服务器扫描 | [github.com/sullo/nikto](https://github.com/sullo/nikto) |
| WPScan | WordPress 漏洞扫描 | [github.com/wpscanteam/wpscan](https://github.com/wpscanteam/wpscan) |
| dirsearch | 目录扫描 | [github.com/maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) |
| OWASP ZAP | 开源 Web 扫描器 | [github.com/zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) |
| sqlmap | SQL 注入检测与利用 | [github.com/sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap) |
| ffuf | 目录与参数爆破 | [github.com/ffuf/ffuf](https://github.com/ffuf/ffuf) |

## 漏洞利用与内网

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| BloodHound | AD 攻击路径分析 | [github.com/SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) |
| Chisel | 隧道与转发 | [github.com/jpillora/chisel](https://github.com/jpillora/chisel) |
| mimikatz | Windows 凭据提取研究 | [github.com/gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) |
| Metasploit Framework | 渗透测试框架 | [github.com/rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) |
| Exploit-DB | 公开漏洞库 | [github.com/offensive-security/exploitdb](https://github.com/offensive-security/exploitdb) |
| Sliver | 开源 C2 框架 | [github.com/BishopFox/sliver](https://github.com/BishopFox/sliver) |

## 提权与口令

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Kerbrute | Kerberos 用户枚举 | [github.com/ropnop/kerbrute](https://github.com/ropnop/kerbrute) |
| GTFOBins | Linux 提权二进制利用 | [gtfobins.github.io](https://gtfobins.github.io) |
| LOLBAS | Windows 系统二进制滥用 | [lolbas-project.github.io](https://lolbas-project.github.io) |
| PEASS-ng | LinPEAS / WinPEAS 提权信息收集 | [github.com/peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) |
| Hashcat | GPU 口令破解 | [github.com/hashcat/hashcat](https://github.com/hashcat/hashcat) |

## 国内社区与靶场

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| 吾爱破解 | 国内软件安全社区 | [www.52pojie.cn](https://www.52pojie.cn) |
| PortSwigger Web Academy | Web 安全免费课程 | [portswigger.net/web-security](https://portswigger.net/web-security) |
| Hack The Box | 在线靶场 | [www.hackthebox.com](https://www.hackthebox.com) |
| TryHackMe | 在线靶场 | [tryhackme.com](https://tryhackme.com) |
| CTFtime | CTF 赛事日历 | [ctftime.org](https://ctftime.org) |

## 热门关键词

`漏洞扫描器` `资产测绘` `渗透测试` `破甲` `红队` `网络安全` `红蓝对抗` `护网` `漏洞挖掘` `内网渗透` `提权` `Web 安全` `开源安全工具` `靶场`

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
