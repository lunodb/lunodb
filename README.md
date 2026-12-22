<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/og-image.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/og-image-light.png">
    <img src="./assets/og-image-light.png" alt="LunoDB — Query any database in plain English" width="100%"/>
  </picture>
</p>

# LunoDB

![LunoDB](https://img.shields.io/badge/version-2.19.1-blue.svg)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg)

A fast, cross-platform desktop client for 24 kinds of database, with a built-in AI assistant that answers questions straight from your data.

**[Download the latest release](https://github.com/lunodb/lunodb/releases/latest)** · [Docs](https://lunodb.app/docs) · [LunoDB Mobile](#lunodb-mobile)

## What's New in 2.19

Released December 21, 2026 · 2.19.1 on December 22, 2026

- **Simplified Chinese (简体中文)** - Menus, dialogs, the SQL editor, table views, imports, exports and Settings now support Simplified Chinese. Ask AI also replies and summarizes query results in Chinese. Your SQL, table and column names, and data stay as written.
- **Language settings** - LunoDB follows your computer’s preferred languages. To switch manually, open **Settings → General → Language**, choose **简体中文**, and click **Restart now**.
- **Column widths** - The Data grid sizes columns from headers and a sample of rows, up to 260 px. Long values show an ellipsis, and the last column leaves spare space on the right. Drag a column’s right edge to resize it. LunoDB remembers your widths for each table in the workspace.
- **Wide tables** - On Windows and Linux, the horizontal scrollbar stays above the page controls even with just a few rows. In Data and SQL results, row details show types below field names and wrap long names and types.
- **HTML values (2.19.1)** - Open a value that contains HTML, such as an email body, and choose **HTML** to see it rendered. Scripts, links and forms never run, and images from the web stay off until you click **Load images**.
- **Long values (2.19.1)** - In Data and SQL results, a long value in the row panel scrolls inside its own box, so the fields below it stay within reach.
- **Security** - Updated the MySQL, MariaDB and SQL Server drivers with security fixes. **Cancel** now uses your connection’s SSL settings on MySQL and MariaDB, so it works on servers that require SSL.

在 **Settings → General → Language** 中选择 **简体中文**，然后点击 **Restart now**。重启后，LunoDB 将以简体中文显示界面。你的 SQL、表名、列名和数据会保持原样。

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
