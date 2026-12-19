# Awesome-Embedded-Mobile-Database

## Top Embedded Mobile Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Offline-First Storage, Local-First Sync & Self-Hosted Mobile Database Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Mobile Database**. These tools provide on-device data storage for mobile applications—covering everything from SQLite and its networked successors to document stores, object databases, and peer-to-peer sync engines that keep apps working without a connection.

**Examples** include SQLite, Realm, ObjectBox, Couchbase Lite, WatermelonDB, RxDB, PowerSync, Ditto, and Nitrite (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted mobile databases, open-source sync engines, and community-driven local storage—ideal for mobile developers seeking data sovereignty, avoiding per-device or per-connection SaaS fees, and maintaining full control over their on-device data layer. The open-source landscape is genuinely functional: **RxDB** offers an Apache-2.0 core with pluggable storage and a replication protocol , **WatermelonDB** provides a React Native-focused SQLite-backed database with lazy loading , and **ObjectBox** delivers a fast, lightweight mobile-first database with an open-source core .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[PowerSync](https://www.powersync.com/)**  
  **Managed sync layer for offline-first mobile apps.** Sits on top of SQLite (often with SQLCipher encryption) to provide delta-based synchronization between on-device databases and a backend like Supabase or self-hosted PostgreSQL . Handles conflict resolution (typically last-write-wins) and only syncs changed records, not the entire database . Positioned for teams wanting offline-first architecture without building custom sync infrastructure .

- **[Ditto](https://ditto.live/)**  
  **Peer-to-peer sync platform with mesh networking.** Native SDKs let devices discover each other and sync over **Bluetooth LE, peer-to-peer WiFi, and LAN** with no server and no internet in between—works in planes, stores, or vehicles with no infrastructure . **Pricing**: Free tier includes **10 cloud device connections, 2 GB storage, and 5 GB data transfer** with no SLA; Pro adds 1,000 connections and 50 GB storage with overage charges per additional connections/storage/transfer . **Critical caveat**: **the sync engine is closed source**—SDKs ship as compiled packages, so storage format, merge semantics, and failure behavior are only observable from the outside . Best for fleets of native mobile devices needing serverless mesh sync in infrastructure-free environments.

- **[Firebase Firestore (Offline Persistence)](https://firebase.google.com/docs/firestore)**  
  **Managed NoSQL database with built-in offline persistence.** **Offline persistence is enabled by default on Android and Apple platforms** and can be enabled on the web . Reads and writes work while offline and automatically sync when connectivity returns—no custom offline queue required . **Realtime sync** via document/query listeners that rebuild UI on data changes . Positioned for Flutter and mobile apps needing scalable cloud NoSQL with offline caching out of the box .

## Open-Source GitHub Projects

- **[RxDB](https://github.com/pubkey/rxdb)**  
  **The most complete open-source local-first JavaScript database with a replication protocol.** **Apache 2.0 core** with optional premium plugins—no field-of-use restriction . **Runs in React Native, Expo, Capacitor, Ionic, browsers, Node.js, and Electron** . **Stores JSON documents in a storage you pick per platform**—on mobile, SQLite or Expo file system . **Replication protocol syncs with whatever backend you already run**: HTTP, GraphQL, WebSocket, CouchDB, Firestore, or custom transport . **Offline-first**: all reads and writes go to the local database; the app works without a connection . **Trade-offs**: **the SQLite trial storage in the core is for evaluation**—production storages for React Native and Capacitor are part of paid Premium Plugins . **Not ideal for heavy relational queries**—use SQLite directly for joins over many tables . **Best for JavaScript/TypeScript teams** wanting a local-first database with a flexible replication layer and no per-device metering.

- **[WatermelonDB](https://github.com/Nozbe/WatermelonDB)**  
  **The most React Native-focused open-source database with lazy loading.** **Built on SQLite**, designed for React Native apps . **Lazy loading** keeps memory usage flat—records load on demand as the UI needs them, not entire collections into memory . **Sync is client-side only**—WatermelonDB provides the client protocol, but **you must bring your own backend** . **Trade-off**: **not a sync framework**—SQLite gives you a database, not change tracking or conflict resolution; you build those yourself or pair with PowerSync . **Best for React Native teams** wanting a fast, SQLite-backed local database with lazy loading and a sync-ready client protocol.

- **[ObjectBox](https://github.com/objectbox/objectbox-java)**  
  **The fastest open-source mobile-first object database.** **Open-source core**—fast, lightweight, and designed specifically for mobile and IoT . **Object-oriented data model** with no SQL, no ORM overhead, and no server . **Trade-off**: **not a general-purpose database**—it excels at object storage and retrieval but lacks the relational query flexibility of SQLite . **Best for mobile apps** needing high-performance object persistence with minimal footprint.

- **[Couchbase Lite](https://github.com/couchbase/couchbase-lite-ios)**  
  **Embedded NoSQL document database with sync to Couchbase Server.** **Partly proprietary, partly open-source**—Couchbase Lite is **BSL 1.1** . **JSON document storage** with **database encryption via SQLCipher (256-bit AES)** . **Central data sync and P2P data sync** supported . **Unofficial Flutter plugin** for Couchbase Lite Community Edition . **Trade-off**: **not fully open-source**—BSL 1.1 has usage restrictions; review before commercial deployment . **Best for teams already on Couchbase Server** wanting embedded mobile sync with enterprise backing.

- **[Realm (Open Core)](https://github.com/realm/realm-core)**  
  **The object database that pioneered mobile-first storage.** **Partially open-source**—core is free/open-source, but **MongoDB deprecated Atlas Device Sync in September 2025** and removed Device Sync on September 30, 2025 . **Still available as an on-device database** for iOS, Android, React Native, and Flutter, but **sync is no longer provided** . **Trade-off**: **not recommended for new projects needing sync**—the sync layer is gone; existing apps must migrate to alternatives . **Best for legacy Realm deployments** that don't require cloud sync.

- **[Nitro (NOsql Object) Database](https://github.com/nitrite/nitrite-java)**  
  **The most feature-complete open-source embedded document store for JVM and mobile.** **Apache 2.0 licensed**, Java/Kotlin with Rust and Flutter/Dart ports . **Embedded, serverless**—runs in-memory or file-based persistent store . **Document-oriented with schemaless collections** and object repositories . **Extensible storage engines**: **MVStore** (default) and **RocksDB** . **Indexing and full-text search**, simple query API, **transaction support**, schema migration, and **encryption support** . **Android compatibility (API Level 26)** . **Best for JVM/Android teams** wanting a document store with transactions, indexing, and encryption—not a sync engine, but a complete embedded database.

### Additional Strong Open-Source Options

- **SQLite** (Public Domain) — **The most widely deployed embedded mobile database**—included with iOS and Android since the beginning . **Relational, file-based, single-writer with WAL mode for concurrent readers** . **No built-in replication**—sync requires add-ons like Turso/libSQL, LiteFS, or PowerSync . **Best for apps needing full SQL control** with zero dependencies; pair with a sync layer for offline-first.
- **Turso/libSQL** (MIT) — **Open-source fork of SQLite adding server mode, HTTP replication, and embedded replicas**—local SQLite files that sync from a remote primary . **Reads hit local disk; writes go to remote primary then sync back** . **Trade-off**: **embedded replica sync latency**—writes may lag until the next sync interval or explicit `sync()` call . **Best for edge apps needing SQLite compatibility with network replication**.
- **LiteFS** (Apache 2.0) — **FUSE-based filesystem replication for SQLite**—the database file is literally on the same machine as the app; reads are local disk reads . **Write forwarding** supported; **free and open source**—you pay Fly.io for compute . **Trade-off**: **requires running on Fly.io** for tightest integration . **Best for read-heavy apps already on Fly.io**.
- **dart_lmdb2** (MIT) — **Dart wrapper for LMDB**—ultra-compact native library (<150KB), zero-copy reads via memory mapping, ACID compliance, copy-on-write crash resistance . **Not a general-purpose database**—no efficient value queries, no time-series/streaming . **Best for Dart/Flutter apps needing fast key-value storage** with minimal footprint and battery efficiency .
- **Nitrite Flutter** (Apache 2.0) — **Flutter/Dart port of Nitrite**—embedded document store with the same features as the Java version . **Best for Flutter teams** wanting a document database alternative to SQLite with indexing and encryption.

**Frameworks for building custom systems**: Choose **RxDB** for JavaScript/TypeScript with flexible backend sync , **WatermelonDB + PowerSync** for React Native offline-first with delta sync , or **SQLite + Turso/libSQL** for SQL-native apps needing embedded replicas . For serverless mesh sync, **Ditto** provides Bluetooth/WiFi P2P—but with a closed-source engine .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded mobile databases store sensitive user data on-device; enforce encryption at rest (SQLCipher, ObjectBox encryption, Nitrite encryption) and validate sync layer security before transmitting data to backends.
- **Mobile database choice depends on whether you need local-only storage, managed cloud sync, or custom backend replication.** **SQLite is the universal foundation**—included with iOS and Android, but **no built-in replication** . **Realm's sync layer was removed in September 2025**—do not start new projects relying on Atlas Device Sync . **Ditto's engine is closed source**—for a database holding user data on devices, that means merge semantics and failure behavior are only observable from outside . **RxDB's core is Apache 2.0**, but **production SQLite storage for React Native is a paid Premium Plugin**—the free trial storage is for evaluation . **Couchbase Lite is BSL 1.1**, not fully open source—review usage restrictions . **Validate whether you need a managed sync service (PowerSync, Firestore), a self-hosted replication protocol (RxDB), or a local-only database (SQLite, ObjectBox, Nitrite)** before committing.

---

**Made for mobile developers, platform engineers, and organizations building offline-first applications.**  
Let's make embedded mobile databases more open, sync-ready, and privacy-preserving.
