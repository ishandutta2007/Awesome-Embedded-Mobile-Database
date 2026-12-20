![Awesome Embedded Mobile Database Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Mobile-Database/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📱 Awesome Embedded Mobile Database

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Offline-First Storage, Local-First Sync, and Self-Hosted Mobile Database Engines**  
*Last updated: December 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Mobile Databases** across **iOS, Android, React Native, Flutter, and Edge** environments. These tools provide on-device data storage—covering SQLite and its networked successors, document stores, object databases, and peer-to-peer sync engines that keep mobile apps fast and reliable offline.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Embedded Database Management Systems (DBMS)** market is estimated at **$5.97 billion to $6.9 billion** (2025–2026), propelled by rapid growth in edge computing, offline-first mobile apps, and on-device AI/vector workloads. While **SQLite** holds a platform-default monopoly in raw deployment volume on iOS and Android, the broader commercial and sync-enabled mobile database sector is **highly fragmented**, with no single winner-take-all vendor dominating cloud-to-edge synchronization, peer-to-peer mesh, and cross-platform reactive storage.

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase Firestore (Offline Persistence)](https://firebase.google.com/docs/firestore)** | **Managed NoSQL database with built-in offline persistence.** Enabled by default on Android and Apple platforms (and opt-in on web). Reads and writes work offline and sync automatically with realtime listeners. | **Blaze (Pay-as-you-go):** $0 fixed fee + ~$0.18/GB/mo storage, ~$0.06 per 100k reads, ~$0.18 per 100k writes/deletes (single-region US). | **Spark Plan (Free Forever):** 1 GiB stored data, 50,000 reads/day, 20,000 writes/day, 20,000 deletes/day, 10 GiB/mo egress. | ~$3.2T–$3.45T market cap (Alphabet / Google; $402.84B FY2025 revenue) |
| **[Ditto](https://ditto.live/)** | **Peer-to-peer sync platform with mesh networking.** Native SDKs sync over Bluetooth LE, P2P Wi-Fi, and LAN with no server or internet required. *Caveat: closed-source sync engine.* | **Pro Tier:** Contact Sales (custom pricing; includes 1,000 concurrent cloud connections, 50 GB storage, 250 GB data transfer, 99% SLA). | **Free Tier (Free Forever):** 10 concurrent cloud device connections, 2 GB storage, 5 GB data transfer, no SLA. | $462M post-money valuation (Series B, est. ~$25M–$27M ARR) |
| **[PowerSync](https://www.powersync.com/)** | **Managed sync layer for offline-first mobile apps.** Sits on top of SQLite (often with SQLCipher) for delta-based sync with Supabase or PostgreSQL. | **Pro Plan:** Starts at $49/mo (includes 30 GB synced/mo, 10 GB hosted, 1,000 peak concurrent clients, 2 service instances; overages $1/GB). | **Free Tier (Free Forever):** 2 GB synced/mo, 500 MB hosted, 50 peak concurrent clients, 2 instances (paused after 1 week of inactivity). | Early-stage private startup (originating from JourneyApps; valuation/ARR undisclosed) |

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[RxDB](https://github.com/pubkey/rxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  **Local-first JavaScript database with a flexible replication protocol.** Apache 2.0 core with optional premium plugins. Runs in React Native, Expo, Capacitor, Ionic, browsers, Node.js, and Electron, syncing with HTTP, GraphQL, WebSocket, CouchDB, or Firestore.

- **[PouchDB](https://github.com/pouchdb/pouchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers)  
  **Open-source JavaScript database inspired by Apache CouchDB.** Stores data locally while offline and automatically syncs with CouchDB and compatible servers when online, supporting mobile webviews, Capacitor, and React Native.

- **[Turso / libSQL](https://github.com/tursodatabase/libsql)** [![GitHub_Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  **Open-source fork of SQLite (MIT) adding server mode, HTTP replication, and embedded replicas.** Local SQLite files sync from a remote primary—reads hit local disk while writes go to the remote primary.

- **[WatermelonDB](https://github.com/Nozbe/WatermelonDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Nozbe/WatermelonDB?style=social&color=white)](https://github.com/Nozbe/WatermelonDB/stargazers)  
  **React Native-focused database built on SQLite with lazy loading.** Keeps memory usage flat by loading records on demand and provides a client-side sync protocol (bring your own backend or pair with PowerSync).

- **[SQLite](https://github.com/sqlite/sqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers)  
  **The most widely deployed embedded mobile database (Public Domain).** Included natively on iOS and Android. Relational, file-based, single-writer with WAL mode for concurrent readers.

- **[LiteFS](https://github.com/superfly/litefs)** [![GitHub_Stars](https://img.shields.io/github/stars/superfly/litefs?style=social&color=white)](https://github.com/superfly/litefs/stargazers)  
  **FUSE-based filesystem replication for SQLite (Apache 2.0).** Keeps the SQLite database file local to the app for fast reads with write forwarding support.

- **[ObjectBox](https://github.com/objectbox/objectbox-java)** [![GitHub_Stars](https://img.shields.io/github/stars/objectbox/objectbox-java?style=social&color=white)](https://github.com/objectbox/objectbox-java/stargazers)  
  **High-performance mobile-first object database.** Open-source core designed for mobile and IoT with an object-oriented data model, zero SQL/ORM overhead, and minimal footprint.

- **[Isar](https://github.com/isar/isar)** [![GitHub_Stars](https://img.shields.io/github/stars/isar/isar?style=social&color=white)](https://github.com/isar/isar/stargazers)  
  **Super-fast cross-platform NoSQL database for Flutter.** Built in Rust with asynchronous/synchronous APIs, full-text search, composite indexes, and ACID transactions.

- **[Drift](https://github.com/simolus3/drift)** [![GitHub_Stars](https://img.shields.io/github/stars/simolus3/drift?style=social&color=white)](https://github.com/simolus3/drift/stargazers)  
  **Reactive persistence library for Flutter and Dart built on SQLite.** Provides type-safe SQL queries, schema migrations, and reactive streams.

- **[Couchbase Lite](https://github.com/couchbase/couchbase-lite-ios)** [![GitHub_Stars](https://img.shields.io/github/stars/couchbase/couchbase-lite-ios?style=social&color=white)](https://github.com/couchbase/couchbase-lite-ios/stargazers)  
  **Embedded NoSQL document database (BSL 1.1) with sync to Couchbase Server.** Supports JSON document storage, 256-bit AES encryption via SQLCipher, and central or P2P sync.

- **[Realm (Open Core)](https://github.com/realm/realm-core)** [![GitHub_Stars](https://img.shields.io/github/stars/realm/realm-core?style=social&color=white)](https://github.com/realm/realm-core/stargazers)  
  **Mobile-first object database core.** Available as an on-device database for iOS, Android, React Native, and Flutter. *(Note: MongoDB deprecated and removed Atlas Device Sync in September 2025.)*

- **[Nitrite (NOsql Object) Database](https://github.com/nitrite/nitrite-java)** [![GitHub_Stars](https://img.shields.io/github/stars/nitrite/nitrite-java?style=social&color=white)](https://github.com/nitrite/nitrite-java/stargazers)  
  **Embedded document store for JVM, Android, Rust, and Flutter (Apache 2.0).** Supports MVStore and RocksDB storage engines, full-text search, transactions, and encryption.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded mobile databases store sensitive user data on-device; enforce encryption at rest (SQLCipher, ObjectBox encryption, Nitrite encryption) and validate sync layer security before transmitting data to backends.
- **Realm's sync layer was removed in September 2025** — do not start new projects relying on Atlas Device Sync.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Mobile-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Mobile-Database&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Embedded Mobile Database**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new entries
- 📢 **Share** it with your mobile engineering team

☕ **[Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**
