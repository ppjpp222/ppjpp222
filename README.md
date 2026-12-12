# Hi, I'm Andy 👋

Indie builder running a **personal AI agent stack that operates around the clock** — market research, a simulated trading desk, scheduled news reports, and home automation, all orchestrated by agents I build, maintain, and debug myself.

## The stack, in production every day

| Time (CST) | What runs |
|---|---|
| 07:30 | Morning news report — overnight domestic/international events, finance implications |
| 09:00 | Pre-open global markets report — overnight US, Korea/Japan open, HK futures, FX, gold/oil |
| 09:20 | Trading desk decision — call-auction prices, announcements, one executable instruction |
| 15:10 | Close-of-day settlement & review — P&L, journal, next-day plan |
| 19:45 | Evening news report — the day's headlines, policy signals, tomorrow's watch items |

Everything is delivered to WeChat automatically, with a copy in my agent console.

## What I've built

- **A-share simulated trading desk** — mirrors a real portfolio 1:1 and trades under hard rules enforced by the agent: single position ≤ 40% of total assets, every trade carries a stop-loss, no averaging down in distressed names, buys announced *before* execution, decisions on real-time quotes only. Data layer: Tencent real-time quotes + Tushare (15,000-point relay) for announcements, money flow, chip distribution, pledge/unlock checks.
- **Grok-powered X research layer** — Grok Build CLI wired into the agent workflow as the real-time X search backend. It feeds the 09:00 pre-open report (overnight X discussion on US semis, Fed expectations, China ADRs) and ad-hoc topic research. Full write-up: [grok-build-x-search](https://github.com/ppjpp222/grok-build-x-search).
- **Automation systems** — QingLong-based daily check-in automation (60+ scheduled tasks, watchdog-supervised), a WeChat message bridge on Tencent's iLink protocol for agent notifications, an Android remote-control MCP bridge for phone operation, and a PC file/command bridge over Tailscale.
- **Agent skills** — reusable skill packs my agents load on demand: social-media research (ScrapeCreators), last-30-days topic research, cinematic video generation workflows, A-share data pipelines.

## How I use Grok

I'm a **paying Grok Premium subscriber**. Grok Build CLI (standalone 1.x) is the X-search layer of the stack: headless, scoped, read-only searches with source links, run before every market open and throughout the day for research. My weekly quota has already hit **100%** once and stalled the workflow until reset — for always-on agents, the usage pool is the bottleneck, not interest.

I'm applying to **Grok for Builders** to move Grok from rationed use to a 24/7 component, test early models inside a real production-like agent setup, and report concrete feedback: tool-use failures, search latency, session-expiry behavior, quota dynamics from a heavy daily user.

📫 X: [@ppjpp222](https://x.com/ppjpp222)
