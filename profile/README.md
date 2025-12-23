# 🐦🦧 Tweetapus

Welcome to Tweetapus — the cheeky, modern toolkit for collecting, enriching, and preserving tweets (X posts) with a privacy-first, crypto-aware twist. Think of it as your friendly ape archivist: it fetches tweets, attaches verifiable metadata, optionally signs or pins content, and gives you simple APIs and CLI tools to work with tweet data. 🚀🧭

> Short version: Tweetapus helps you capture tweets, attach meaning and integrity (crypto), and store or serve them in reproducible ways. Perfect for researchers, archivers, builders, and curious apes. 🐵✨

---

## 🧾 What Tweetapus Does

- 🕵️‍♀️ Fetches tweets (via API or scraping adapters)
- 🔗 Enriches tweets with metadata (timestamps, author snapshots, language, media hashes)
- 🔐 Optionally signs tweet payloads for verifiable integrity using your keys
- 🛰️ Stores or pins content to IPFS, local DBs, or other backends
- 📡 Exposes a tiny HTTP API and a CLI for automation and pipelines
- 📚 Produces exportable datasets (JSONL/CSV/NDJSON) for analysis

---

## ✨ Key Features

- Fast, minimal, and scriptable — CLI-first design
- Pluggable backends (filesystem, SQLite, Postgres, IPFS)
- Crypto-friendly: sign, verify, and timestamp tweet captures
- Metadata-rich: author snapshot, provenance notes, media checksums
- Lightweight API for integration into downstream apps
- Designed for reproducible research and archives

---

## 🚀 Quick Start (CLI)

Install (example with pip — replace with your package manager):
```bash
pip install tweetapus
```

Save a tweet by ID:
```bash
tweetapus fetch --id 1700000000000000000 --out ./captures
```

Fetch and sign with a local key:
```bash
tweetapus fetch --id 1700000000000000000 --sign-key ~/.tweetapus/key.pem --out ./signed-captures
```

Run the tiny HTTP server to serve captures:
```bash
tweetapus serve --dir ./signed-captures --port 8080
# Then visit http://localhost:8080/1700000000000000000
```

Export captures to NDJSON for analysis:
```bash
tweetapus export --db ./captures.db --format ndjson --out export.ndjson
```

---

## 🧩 How It Works (high level)

1. Fetch: Pull the tweet text, media URLs, author profile snapshot, and engagement metadata.
2. Normalize: Convert to a canonical JSON structure with consistent fields.
3. Enrich: Add derived fields — language, media checksums, capture timestamp, source adapter.
4. Sign (optional): Create a cryptographic signature over the canonical payload to prove integrity.
5. Store: Save locally, into a DB, or pin to IPFS for decentralized persistence.
6. Serve / Export: Provide APIs and exports for downstream use.

---

## 🛠️ Integrations & Backends

- Storage: local filesystem, SQLite, Postgres, IPFS
- Signature: ED25519 / RSA (pluggable)
- Input adapters: Official X API, OAuth, or headless-browser scraping adapter
- Output formats: JSON, NDJSON, CSV

---

## 📦 Usage Scenarios

- Academic research: Build reproducible datasets of tweet captures with provenance. 🎓
- Archival projects: Preserve tweets and media offsite (IPFS) or in cold storage. 🗃️
- Legal & compliance workflows: Keep verifiable copies with cryptographic signatures. 🛡️
- Personal backups: Save your timeline or that thread you care about. 💾

---

## 😂 Browsing the Interwebz — Hilarious Jokes & One-Liners

Because no README is complete without a few internet-flavored dad jokes, ridiculous puns, and low-effort attempts at comedy. Read responsibly.

- "Why did the tweet go to therapy? It had too many unresolved threads." 🧵🛋️  
- "I asked Tweetapus to archive my procrastination. It returned a 404: motivation not found." ⏳🔎  
- "Tried to pin a meme to IPFS. Now my hard drive has feelings." 🖼️❤️‍🔥  
- "My archive is like my browser history: highly organized chaos and 37 tabs I’ll never open again." 🗂️🫠  
- "Tweetapus walked into a cache. Cache said, 'We meet again.' Tweetapus: 'You again? I cleared you last week.'" 🧹😅  
- "Why don't archives tell secrets? Because they always keep things in *storage*." 🤐📦  
- "Signed a tweet with ED25519. It replied, 'Wow, you really committed to this relationship.' 💍🔐"  
- "I tried to export to CSV but it wanted to be free-form like a modern poem. So I gave it NDJSON." 📜➡️🧾  
- "Developer: 'Works on my machine.' Tweetapus: 'Lucky you — my machine is a cloud of tiny monkeys.' ☁️🐒"  
- "If a tweet falls in the internet and no one is around to retweet it, does it still need archiving?" 🤔🌲  
- "Me, opening the archive folder: 'Are we sure this is my personality?' Folder: 'We have receipts.' 📁🧾"  
- "Pro tip: If you want dramatic flair in your archive, add a capture timestamp and a thunderclap sound effect (not included)." ⏰⚡

---

## 🤝 Contributing

We ❤️ contributions! Whether it’s a bug fix, an adapter (e.g., Mastodon, Bluesky), or feature request — open an issue or send a PR.

- Fork the repo
- Create a feature branch
- Add tests for new behavior
- Submit a PR with a clear description

---

## 📜 License & Contact

Licensed under MIT — use, study, and remix freely. If you want to chat: open an issue or reach out via the repo. For secure key handling or operational guidance, check the docs in the /docs folder.

---

## 🐵 Final Thoughts

Tweetapus is a small, modern tool with big goals: preserve truthy copies of social posts, add verifiable metadata, and make downstream analysis simple and auditable. Ready to start archiving like an ape? 🔧✨

Happy capturing — and may your archives be robust and emoji-filled. 🎉🗂️
