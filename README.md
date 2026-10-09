<div align="center">

# 🐋 wallink

**A fully on-chain LinkTree — profiles, links and metadata live on Sui, served from Walrus Sites.**

![Sui](https://img.shields.io/badge/Sui-network-6FBC4F?style=flat-square)
![Move](https://img.shields.io/badge/smart%20contracts-Move-000?style=flat-square)
![Walrus](https://img.shields.io/badge/hosting-Walrus%20Sites-00C2FF?style=flat-square)
![Stars](https://img.shields.io/github/stars/ifrankerem/wallink?style=flat-square)

</div>

> A decentralized LinkTree built by [@ifrankerem](https://github.com/ifrankerem),
> [@erenakay1](https://github.com/erenakay1) and [@Theedevriim](https://github.com/Theedevriim)
> for the Sui Hackathon.

---

## 📋 Table of Contents

- [About](#about)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Key Learnings](#key-learnings)
- [Roadmap](#roadmap)
- [Author](#author)

---

## 📖 About

**wallink** is a LinkTree rebuilt to be **trustless**. Each profile is an
on-chain object on Sui holding the name, bio, avatar (a Walrus blob ID), links
and theme; the frontend is a static site served straight off **Walrus Sites**
with no backend in the trust path.

Everyone can view them by object ID or SuiNS name — no server holds your list.

---

## ⚙️ How It Works

1. The user connects a wallet and **creates / edits / publishes** a profile.
2. Profile fields are written into a Move object on Sui.
3. Avatar images go to **Walrus** storage; the blob ID is stored on-chain.
4. Resolution runs through Move dynamic fields (name → object_id).
5. The rendered site is published to **Walrus Sites** and pinned for N epochs.

Each profile is reachable at a URL derived from its object ID, or from a SuiNS
name if one is registered.

---

## 🏗️ Architecture

```
Sui blockchain                     Walrus storage
┌────────────────────────┐         ┌──────────────────────┐
│ LinkTreeProfile object │─blob──▶ │ avatars / assets     │
│ Dynamic field: name→O  │         │ epochs pinned        │
└──────────┬─────────────┘         └──────────────────────┘
           │ RPC
           ▼
  Frontend (React + Vite + TS + dApp Kit)
  └── deployed as a Walrus Site (static)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Smart contracts | **Move** on the Sui network |
| Data | Sui RPC, Mysten TypeScript SDK |
| Wallet / auth | Mysten dApp Kit, SuiNS |
| Frontend | React, Vite, TypeScript |
| Hosting | Walrus Sites (site-builder CLI) |

---

## 🚀 Getting Started

**Prerequisites:** Node.js and npm, a Sui wallet, Sui CLI.

```sh
git clone https://github.com/ifrankerem/wallink.git
cd wallink
npm install
npm run dev          # local frontend
```

Publish the Move contract:

```sh
cd move && sui client publish --gas-budget 100000000
```

---

## 📤 Deployment

```sh
npm run build
site-builder deploy ./dist --epochs 1
```

Deployment uses `site-builder` against `ws-resources.json`; the site object
owner controls later updates.

---

## 🧠 Key Learnings

- Building a **fully on-chain dApp** with Sui and Move.
- Serving a frontend straight from **decentralised storage** with Walrus Sites.
- Storing references in **dynamic fields** and resolving them by a readable key.
- Combining **SuiNS** identity with a Web2-style profile layout.

---

## 🗺️ Roadmap

- Multi-profile management per wallet
- More theme and on-chain configuration options
- zkLogin for users without a wallet
- Sponsored transactions via the Enoki SDK

---

## 📄 License

Built for the **Sui Hackathon** — open for educational and portfolio use.

---

## 👤 Author

**İrfan Kerem Arslan** — [@ifrankerem](https://github.com/ifrankerem) with
[@erenakay1](https://github.com/erenakay1) and [@Theedevriim](https://github.com/Theedevriim)

---

## 🙏 Acknowledgements

- [awesome-readme](https://github.com/matiassingers/awesome-readme) — structure inspiration for this README