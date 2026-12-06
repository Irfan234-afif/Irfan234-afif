### Hi, I'm Irfan 👋

**ERP and systems engineer based in Jakarta.** By day I design and build the systems a multi-entity business runs on: ERP first, plus the POS, warehouse, RFID and HR systems around it. After hours I go much closer to the metal: macOS on PC hardware, Wi-Fi kexts, Wine for Mac gaming, and arm64-to-x86-64 translation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/irfan-afifi-b38b83247)
[![Email](https://img.shields.io/badge/apipiirpan%40gmail.com-555?style=flat&logo=gmail&logoColor=white)](mailto:apipiirpan@gmail.com)

---

#### 🏢 Day job: enterprise systems

Developer & Systems Analyst for a multi-brand retail, wholesale and F&B group (16 subsidiaries, ~200 stores).

- **ERP** · Leading the Oracle NetSuite OneWorld rollout across all 16 subsidiaries, from requirements to post-go-live support: intercompany and elimination, consolidation, consignment, average costing, revenue recognition. SuiteScript 2.1, SuiteQL, SuiteFlow.
- **POS ↔ ERP** · ETP Unify POS integration, legacy POS migration from five retail databases into NetSuite, and a SQL reconciliation pipeline between the two.
- **Data** · An in-house PostgreSQL warehouse on a medallion architecture (Sling, dbt, Prefect), plus a watermark-based SuiteQL replication pipeline that replaced a paid ELT tool.
- **Internal platforms** · A POS-integrated loyalty platform (Python + Vue.js) and a QR-based employee-discount app.

On the Frappe / ERPNext side: two custom apps on ERPNext v16 and Frappe HRMS for an 8-branch services company, covering budget commitment control, a configurable multi-level approval engine, and Indonesian payroll compliance (PPh 21, BPJS). Delivered spec-first, 89 merged PRs so far.

> Most of this work belongs to my employer and clients, so it lives in private repositories (the contribution graph counts it). Happy to walk through the designs in a call.

#### 🔧 After hours: macOS, drivers and translation layers

| Project | About |
|---|---|
| **[Stela](https://github.com/Irfan234-afif/Stela/commits/wifi-gpu?author=Irfan234-afif)** · Rust | Independent fork of a UEFI layer that boots Apple-silicon macOS on x86-64 PCs through arm64-to-x86-64 translation. Brought up the **Realtek RTL8852BE** Wi-Fi path from Linux rtw89 (firmware download, 2.4/5 GHz channel tuning at 20/40/80 MHz, HT/VHT/HE capabilities, group-rekey handling) and started **AMD Cezanne (Ryzen 5000G) iGPU** support. |
| **[Liberator](https://github.com/Irfan234-afif/liberator)** · C | Fork of nullmoth's Liberator, which installs macOS 27, an Apple-silicon-only release, on OpenCore PCs and Intel Macs, running arm64 app code through an interpreter and translator. |
| **[AirPort_RTW89](https://github.com/Irfan234-afif/AirPort_RTW89/commits/tkip-group-cipher?author=Irfan234-afif)** · C | macOS kext for Realtek RTW89 Wi-Fi cards. Added WPA/WPA2 mixed-mode support (TKIP group cipher) and made the bundle build on Apple-silicon Macs. |
| **[Bridgeplay](https://github.com/raymondchins/Bridgeplay/pull/1005)** · Wine | Windows Steam games on Mac. Proposed a per-game Steam-overlay switch that fixes eFootball running in slow motion. |

#### 🧰 Stack

- **Enterprise** · Python · Frappe / ERPNext / HRMS · Oracle NetSuite (SuiteScript 2.1, SuiteQL, SuiteFlow) · PostgreSQL · SQL Server · MariaDB · dbt · Prefect · Vue.js · Node.js
- **Systems (after hours)** · Rust · C · macOS kexts · OpenCore · Wine
- **Mobile (earlier work)** · Flutter · Kotlin · SwiftUI
- **Tooling** · Docker · GitHub Actions · Nginx · Linux · Claude Code + MCP
