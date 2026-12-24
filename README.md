## Hi👋

Full-stack developer building live web apps, smart contracts, bots and AI tooling, mostly with **Claude Code**. I plan the work, review and test what the AI produces, deploy it and support the people using it.

Based in the UK · open to relocation · 📧

---

### Projects

Some repositories are private. **I'm happy to give access to anyone who'd like to review them.** Just get in touch.

| Project | What it is | Stack | Links |
|---|---|---|---|
| **SpliceX** | DeFi app that turns tokenised-stock dividends into a portfolio of your choice in one transaction, at the best price across several exchanges. Multisig-controlled admin with a 48-hour delay on risky changes; 232 unit and fuzz tests plus fork tests. | Solidity, TypeScript, Vite, Python, Node.js | [splicex.io](https://splicex.io) · 🔒 private |
| **SpliceX MCP server** | Model Context Protocol server that gives Claude and other AI assistants live, read-only access to SpliceX's on-chain data. Tested, and deploys automatically from GitHub to Cloudflare Workers. | TypeScript, MCP SDK, viem, Cloudflare Workers | [repo](https://github.com/Caratacus888/splicex-mcp) |
| **Policy assistant** | RAG app that answers staff questions from a care home's own policies. PostgreSQL full-text search plus pgvector find the right sections, Claude answers only from them, and every quote is checked word for word in code before it's shown. Safety rules, staff and manager logins, follow-up questions, policy versions, PDF and Word uploads, cost tracking, a 39-question eval set run in CI, 58 tests, and an AWS CloudFormation template. Fictional policies. | TypeScript, PostgreSQL, pgvector, Claude, Docker, AWS | [demo](https://caratacus888.github.io/policy-assistant/demo/) · [repo](https://github.com/Caratacus888/policy-assistant) |
| **AI enquiry triage** | Prototype that stops customer enquiries getting lost in a busy inbox: Claude extracts the facts from each email, fixed rules route it to the right person, replies stay as drafts for a human to approve. Tested 10/10, with an n8n workflow. | JavaScript, Claude, n8n | [demo](https://caratacus888.github.io/ai-enquiry-triage/) · [repo](https://github.com/Caratacus888/ai-enquiry-triage) |
| **Pharmacy wholesaler triage** | Concept adapting the same idea for a medicine wholesaler: matches each pharmacy message to the right account, routes it to the right team (urgent patient needs straight to a person) and flags missing details. Fictional data. | JavaScript, Claude | [demo](https://caratacus888.github.io/pharmacy-wholesaler-triage/) · [repo](https://github.com/Caratacus888/pharmacy-wholesaler-triage) |
| **Product copy assistant** | PHP app for an agency's ecommerce clients: Claude writes product descriptions and SEO text in each client's brand voice, fixed checks block banned claims and highlight problems, a person picks, fixes and approves, then it's sent to WooCommerce. Batch import, client rules, data page. 60 tests. Fictional clients. | PHP, MySQL, Claude, WooCommerce API | [demo](https://caratacus888.github.io/product-copy-assistant/demo/) · [repo](https://github.com/Caratacus888/product-copy-assistant) |
| **Cyclopes & Splicers** | Pixel-art NFT collections on DN404, a hybrid standard pairing each NFT with a tradeable token. Each NFT holds its own basket of tokenised stocks, and holders stake to earn a share of trading fees. | Solidity, TypeScript, Python | [cyclopes.splicex.io](https://cyclopes.splicex.io) · [splicers.splicex.io](https://splicers.splicex.io) · 🔒 private |
| **Forge Protocol** | Automated trading vaults with a Next.js dashboard, and Python agents running around the clock on live price feeds. | Next.js 15, React 19, TypeScript, Python, SQLite, Solidity | 🔒 private (closed beta) |
| **Forge Command Center** | User dashboard for Forge Protocol where users set the parameters their trading agents run with. | Next.js, React, TypeScript | 🔒 private |
| **Cosmo Cat (CATX)** | Website for a crypto token that rewards its traders in SPCX tokenised stock. | HTML, CSS, JavaScript | [cosmocatx.io](https://cosmocatx.io) · [repo](https://github.com/Caratacus888/CosmoCatXWebsite) |
| **Bertdropper** | Bulk payment tool that checks every address, duplicate and balance first, so a payout never half-completes. | React, TypeScript | [dropper.bertonink.com](https://dropper.bertonink.com) · [repo](https://github.com/Caratacus888/Bertdropper) |
| **Bert Bot** | Always-on Telegram bot that turns live blockchain events into real-time alerts. | Node.js | [t.me/BertBuyBot](https://t.me/BertBuyBot) · 🔒 private |
| **Inkscriptions** | Image-to-ASCII art web app. | JavaScript, HTML Canvas, Tailwind, Firebase | [inkscriptions.bertonink.com](https://inkscriptions.bertonink.com) · [repo](https://github.com/Caratacus888/Inkscriptions) |

---

### Skills

**Languages & frameworks:** TypeScript, JavaScript, React, Next.js, Vite, Node.js, Python, PHP, Solidity, HTML/CSS, Tailwind
**Backend & data:** SQL (PostgreSQL, MySQL, SQLite), pgvector, Google Cloud (Compute Engine, Firebase), AWS CloudFormation (ECS Fargate, RDS), REST APIs, n8n, Cloudflare Workers, background services
**AI:** Claude API, RAG, evals, guardrails, MCP
**Testing & workflow:** Foundry (unit, fuzz, fork tests), Vitest, Playwright, Docker, Git & GitHub, CI/CD (GitHub Actions), Claude Code and other coding agents
