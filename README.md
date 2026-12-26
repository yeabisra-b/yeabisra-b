# Yeabisra Bizuwork

I’m a full-stack engineer in Addis Ababa, Ethiopia. I build software that keeps working when the internet drops, from checkout systems for retailers to mobile ledgers for shop owners.

**Open to full-time backend and full-stack roles** · [Email me](mailto:byeabisra@gmail.com) · [LinkedIn](https://linkedin.com/in/yeabisrabizuwork)

## Debter POS · Offline checkout

I built [Debter POS](https://debterpos.com) for Ethiopian retailers. Cashiers can complete a sale in Amharic or English even when the shop is offline. [Try the checkout demo →](https://debterpos.com/demo)

The connection can drop after the server records a sale but before the register gets confirmation. How can the register retry without counting the sale twice?

I built the sync logic in TypeScript. Each register numbers its sales and saves them in IndexedDB. On reconnect, the React app resends pending sales. The NestJS API checks each register’s sequence numbers to catch duplicates and records each new sale and its stock changes in one PostgreSQL transaction.

## Code you can try

### [tclip](https://github.com/yeabisra-b/tclip) · Rust

I wrote a small CLI to copy command output straight to the clipboard. Here’s how I copy the latest commit summary from a local Git repository.

```sh
cargo install tclip
git log -1 --oneline | tclip
```

The [published crate](https://crates.io/crates/tclip) handles local copying. The GitHub build also lets you copy from a remote shell over SSH using OSC 52 or a tunnel.

### More repositories

- **Inventory System** pairs a [Flutter client](https://github.com/yeabisra-b/inventory_system_frontend) with an [Express API](https://github.com/yeabisra-b/inventory_system_backend). You can trace a part’s stock balance through deliveries and sales.
- **[Property Rentals](https://github.com/yeabisra-b/Home-Car-Rental-App)** is a Flutter app where owners list units, manage leases and message tenants.
- **[VERS](https://github.com/yeabisra-b/vers-Front-end)** gives registration staff and reviewers separate Next.js dashboards for recording and approving vital events.
