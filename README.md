<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/og-image.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/og-image-light.png">
    <img src="./assets/og-image-light.png" alt="LunoDB — Query any database in plain English" width="100%"/>
  </picture>
</p>

# LunoDB

![LunoDB](https://img.shields.io/badge/version-2.20.1-blue.svg)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg)

A fast, cross-platform desktop client for 24 kinds of database, with a built-in AI assistant that answers questions straight from your data.

**[Download the latest release](https://github.com/lunodb/lunodb/releases/latest)** · [Docs](https://lunodb.app/docs) · [LunoDB Mobile](#lunodb-mobile)

## What's New in 2.20

Released December 27, 2026 · 2.20.1 the same day

- **Read-only on your phone** - A connection you marked read-only now arrives read-only in LunoDB Mobile, with its safe mode choice and folders. This needs LunoDB Mobile 3.0.1 or later. Already exported? Update both apps and scan a new code.
- **New AI models** - Claude Opus 5.6, Sonnet 5.6 and Fable 5.2, GPT-6.3 Astra, GPT-6.2 Astra and Sol, GPT-6.1 Terra, and Gemini 4 Carbon, Neon, Hydrogen and Helium. New OpenAI and Google setups start on GPT-6.3 Astra or Gemini Helium, and each Gemini model offers its thinking levels, up to Extra high. Retired models, such as GPT-4o, GPT-5 and Claude Sonnet 4.5, move you to their closest replacement.
- **An honest AI budget** - Usage now shows what each model really costs, Chat counts toward your budget, and Chat and Filter with AI stop when you reach it. Apple Intelligence and Ollama keep working. If you set a budget, check that it still suits you.
- **Copy from read-only results** - Double-click a value in query results to select and copy it, and use **Open in editor** to view it as text, JSON, a tree or HTML, even on read-only connections and joins.
- **A new logo (2.20.1)** - Look for the blue crescent around three database tiers in your Dock, taskbar or app launcher. LunoDB now uses the same logo on desktop, mobile and the web.
- **Privacy** - AI agents you connect no longer see the host and username of the connections you share, and voice recordings are always deleted from your computer.

LunoDB asks you to accept the updated license agreement once after updating. It now describes more exactly what the apps send and store.

See the [release notes](https://github.com/lunodb/lunodb/releases) for every version.

## Download

| Platform | Builds | Updates |
| -------- | ------ | ------- |
| macOS 12+ | Apple Silicon (`arm64.dmg`) or Intel (`x64.dmg`) | Automatic |
| Windows 10+ | x64 | Automatic |
| Linux (Ubuntu 20.04+ / RHEL 8+) | AppImage (recommended), DEB, RPM, for x64 and ARM64 | AppImage automatic · DEB asks for your password · RPM manual |

**Homebrew (macOS):**

```sh
brew install --cask idevtim/tap/lunodb
```

LunoDB updates itself after installing, so `brew upgrade` leaves it alone unless you pass `--greedy`.

### Upgrade Notes

- **From 1.x:** saved passwords move into your system keychain. If you might go back to 1.x, make a backup in **Settings → Backup** first.
- **PostgreSQL with SSL set to Prefer:** LunoDB no longer sends your password unencrypted to a server that refuses SSL. If your remote server really has no SSL, set its SSL mode to **Disable**.
- **Backups made with 2.8.1 or later** need LunoDB 2.8+ or LunoDB Mobile 2.1.1+ to open.

## Supported Databases

MySQL · MariaDB · PostgreSQL · SQLite · SQL Server · Oracle · MongoDB · Redis · Turso · Cloudflare D1 · ClickHouse · DuckDB · Cassandra · Elasticsearch · Cloud Firestore · Firebase Realtime Database · BigQuery · Snowflake

Plus dedicated entries for Supabase, Neon, CockroachDB, Amazon Redshift, Valkey and OpenSearch.

## Features

- **Interface languages** - English (US and UK), German, Spanish, French, Japanese and Simplified Chinese (简体中文)
- **Connections** - Paste a connection URL, use SSH tunnels and SSL/TLS, group connections in folders, and see every database on a server from one connection
- **Data grid** - Fast paging through millions of rows, filters in plain words, safe editing that shows the SQL before saving, and exports to CSV, JSON, SQL and Excel
- **SQL editor** - Schema-aware suggestions, run one statement or the whole script, query history, saved queries and Explain plans
- **Structure & graphs** - Edit tables, view relationship diagrams, and build charts from your own SQL
- **AI assistant** - Ask a question and get an answer from a read-only query. Works with OpenAI, Anthropic, Google, Grok, DeepSeek, OpenRouter, custom OpenAI-compatible endpoints, or fully on-device with Ollama and Apple Intelligence
- **MCP server** - Let Claude Code, Cursor and other AI agents read the connections you share, read-only (Pro)
- **Safety** - Safe mode for production, passwords stored in your system keychain, and saves that run in a single transaction

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./screenshots/home-screen-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="./screenshots/home-screen-light.webp">
  <img src="./screenshots/home-screen-light.webp" alt="LunoDB data view: customers filtered to the pro plan" width="100%"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./screenshots/editor-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="./screenshots/editor-light.webp">
  <img src="./screenshots/editor-light.webp" alt="LunoDB SQL editor with query results" width="100%"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./screenshots/ai-features-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="./screenshots/ai-features-light.webp">
  <img src="./screenshots/ai-features-light.webp" alt="LunoDB AI assistant answering with a chart of pro customers per country" width="100%"/>
</picture>

## Pricing

LunoDB is **free** for personal and commercial use, with no time limit. Try Pro free for 14 days, no credit card needed.

**Pro Lifetime: $25 once.** No subscription, use it on every computer you own, and get every future update. Have a monthly subscription? Manage it at [lunodb.app/account](https://lunodb.app/account).

| Feature | Free | Pro |
| ------- | ---- | --- |
| Database connections | Up to 2 | Unlimited |
| Basic query editor, CSV export, SSL/TLS | ✓ | ✓ |
| AI features (SQL generation, AI filters, chat) | ✓ | ✓ |
| Schema-aware SQL editor | ✗ | ✓ |
| JSON & SQL export | ✗ | ✓ |
| SQL history & query log | Limited | Unlimited |
| Graphs, AI answer cards, SSH tunnels | ✗ | ✓ |
| Priority support | ✗ | ✓ |

**[Get LunoDB Pro](https://lunodb.app/purchase)**

## LunoDB Mobile

Free on [iOS](https://apps.apple.com/us/app/lunodb/id6756377885) for iPhone and iPad (Android coming soon). Connect to MySQL, PostgreSQL, MariaDB, SQL Server, MongoDB, SQLite and Turso, and move your connections and graphs over from the desktop app with a QR code. [Learn more](https://lunodb.app/mobile)

## Support

- **Docs:** [lunodb.app/docs](https://lunodb.app/docs)
- **Bugs & feature requests:** [GitHub Issues](https://github.com/lunodb/lunodb/issues)
- **Email:** [support@lunodb.app](mailto:support@lunodb.app)
- **Follow:** [X](https://x.com/lunodb_app) · [LinkedIn](https://www.linkedin.com/company/lunodb)

---

**© 2026 LunoDB** • Made with ❤️ by [iDEVTim](https://idevtim.com)
