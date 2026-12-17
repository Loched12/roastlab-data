# roastlab-data — Open-Source Coffee Roast Logs (Loched × RoastLoch)

[![Open RoastLoch](https://img.shields.io/badge/Open%20RoastLoch-lebrew--tech.github.io-c65d2e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lebrew-tech.github.io/RoastLoch/)
[![Open NEXT Web Console](https://img.shields.io/badge/Open%20NEXT%20Console-lebrew--tech.github.io-6b45dd?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lebrew-tech.github.io/RoastSee-NEXT-Console/)
[![RoastLoch Code Repo](https://img.shields.io/badge/RoastLoch%20Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lebrew-tech/RoastLoch)

Public coffee roast telemetry and batch log repository synced directly from **[RoastLoch](https://github.com/lebrew-tech/RoastLoch)** (`LeBrew × Loched`) and the **[RoastSee NEXT Web Console](https://github.com/lebrew-tech/RoastSee-NEXT-Console)**.

这是作者通过 **RoastLoch** 与 **RoastSee NEXT 网页上位机**同步并公开的咖啡烘焙实测数据集（保留 `roastlab-data` 仓库名与 `roastlab-sync/` 目录结构以保持跨端同步与旧配置完全兼容）。

## Included Real Roasts / 已收录实测

- `RL-20261217-02` (`2026-12-17`) — Ethiopia Guji Hambela Custom Natural · 26花魁11 · 定制日晒 (`500g → 436g`, `85.8 Agtron`, `DTR 29.2%`, `NEXT Live + Tough PH 600pro 6-Track`: `Charge 185°C`, `TP 01:17 / 112°C`, `Drop 191°C`)
- `RL-20261217-01` (`2026-12-17`) — Ethiopia Yirgacheffe Washed G1 · 埃塞耶加雪菲水芙蓉 G1 · 水洗 (`150g → 121.4g`, `65.2 Agtron`, `DTR 18.6%`, `NEXT Live + Tough PH 600pro 6-Track`: `Charge 192°C`, `TP 01:08 / 146°C`, `Drop 217°C`)
- `RL-20261216-01` (`2026-12-16`) — Ethiopia Guji Natural (Buku Abel) · 埃塞俄比亚小粒花魁 · 日晒 (`500g → 400g`, `79.1 Agtron`, `DTR 15.8%`, `NEXT Live + Tough PH 600pro 6-Track`: `Charge 187°C`, `TP 01:06 / 93°C`, `Drop 189°C`)
- `RL-20261215-01` (`2026-12-15`) — Ethiopia Guji Natural · 埃塞俄比亚小粒花魁 · 日晒 (`500g → 400g`, `79.4 Agtron`, `DTR 7.9%`)
- `RL-20261214-01` (`2026-12-14`) — Colombia Finca La Florida Washed Papayo · 哥伦比亚弗罗里达庄园 Papayo 发酵水洗 (`250g → 180g`, `85.3 Agtron`, `DTR 9.0%`)

## Repository Layout / 目录结构

```text
.
├─ README.md
└─ roastlab-sync/
   ├─ manifest.json               # Sync index, updatedAt timestamps, deletion tombstones
   └─ roasts/
      ├─ next-live-2026-12-17-662e5f1ee03974ca.json
      ├─ next-live-2026-12-17-c9e72797514b858a.json
      ├─ next-live-2026-12-16-00afc76040e95ad2.json
      ├─ roast-2026-12-15-01.json # Full batch telemetry (curves, nodes, metadata, cupping)
      └─ roast-2026-12-14-01.json
```

## Create Your Own Cloud Sync Repo / 搭建你自己的云同步仓库

RoastLoch is 100% serverless: create your own **Private** or **Public** GitHub repository + a repo-scoped **Fine-grained PAT (`Contents: Read and write`)**, configure it once on desktop and Android tablet, and sync automatically.

Follow the step-by-step setup guide in **[RoastLoch Cloud Sync Guide (中文)](https://github.com/lebrew-tech/RoastLoch/blob/main/README.zh-CN.md#可选的-github-跨设备同步电脑--android-平板或手机)** or **[English Guide](https://github.com/lebrew-tech/RoastLoch/blob/main/README.md#optional-github-sync-computer--android-tablet-or-phone)**.

## Query This Dataset via MCP / 让 AI 通过 MCP 读取本数据集

Use [`roastloch-mcp`](https://github.com/lebrew-tech/RoastLoch/blob/main/mcp/server.mjs) (zero dependencies, Node.js 22+) in read-only mode against this public repository:

```json
{
  "mcpServers": {
    "roastloch": {
      "command": "node",
      "args": ["/absolute/path/to/RoastLoch/mcp/server.mjs"],
      "env": {
        "ROASTLOCH_GITHUB_REPO": "Loched12/roastlab-data",
        "ROASTLOCH_GITHUB_BRANCH": "main"
      }
    }
  }
}
```