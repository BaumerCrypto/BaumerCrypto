# Hey, I'm BaumerCrypto (AKA: BaumerCrypto2.0) 👋

I'm a telecom fiber optic technician (splicer) in Canada <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f1e8-1f1e6.png" height="20" align="top" alt="Canada flag">.&ensp;I've been mining and running all types of cryptocurrency infrastructure since 2017 - GPUs, full nodes, masternodes, staking nodes, ASIC mining, and oracle nodes.

## What I'm Working On

🔷 **DigiDollar Oracle Operator** - I run Oracle Slot 17 (digibyte-maxi) for DigiByte's DigiDollar stablecoin system. I build and maintain the monitoring tools, hardening guides, and deployment scripts that keep my oracle node running 24/7 on a hardened Linux VPS. DigiDollar activated on mainnet on 2026-07-17 at block 23,869,440, and my Oracle Slot 17 is now a live signing oracle in the 7-of-35 MuSig2 quorum. I run two systemd-managed daemons (both on v9.26.7), and `oracle.dgbmaxi.com` is baked into DigiByte Core's mainnet chain parameters as a seed node (v9.26.2+). Along the way I've contributed to launch-strategy and oracle-roster discussions with the core developers.

⛏️ **Crypto Mining Infrastructure** - Solo mining DGB on my own node with [GSS and GSS Miners (formerly GSSM) by MMFP Solutions](https://mmfpsolutions.com/), and mining BTC through my own Bitcoin node and DATUM Gateway on Start9, so I build my own block templates. My ASIC monitoring scripts and Discord webhook alerting were originally developed for my personal setup over the years, and are now shared with fellow crypto hobbyists.

🛠️ **Open Source Tooling** - Everything I build for my own infrastructure gets published so other operators can use it. If it's useful to me, it's probably useful to someone else.

## Repos

| Repo | What It Is |
|------|-----------|
| [digidollar-oracle-tools](https://github.com/BaumerCrypto/digidollar-oracle-tools) | Monitoring scripts, hardening guides, and setup docs for DigiDollar oracle operators. My main project. |
| [crypto-mining-tools](https://github.com/BaumerCrypto/crypto-mining-tools) | Eight monitoring scripts for home miners: temperature protection with automatic mode switching, low-hashrate alerts, Start9/DATUM Gateway health probes, fleet logging, and nightly summaries. Discord webhook alerting. |
| [crypto-node-tools](https://github.com/BaumerCrypto/crypto-node-tools) | Node monitoring you can adapt to your own masternode, node, or oracle, with a PIVX masternode as the full working example. Discord alerts, a daily health card, and a dead-server alert. |

## What I've Built

- **oracle-monitor.sh** (v2.11.4) - ~3,100-line health monitoring system with 14 automated checks: external config file, `--dry-run` mode, `--config` flag for dual-instance monitoring (testnet + mainnet from one script), Discord webhook and email alerting (SMTP/Brevo relay), a daily self-update check against the published release, anti-flap engineering (cooldown timer + hysteresis buffer), quorum-margin tracking with heartbeat-based oracle counting, swap-pressure detection, MuSig2 session monitoring, degraded-consensus detection, an alert when the oracle's node is running but not responding (stuck loading or hung), a debug.log watchdog with safe log auto-rotation and disk-usage warnings, an inbound/outbound peer split, a DigiDollar economy line on the health summary, a chain-vs-label misconfiguration check, and a report-only peer version census that warns when outbound peers below the minimum DigiByte Core version crowd out current ones, shown as one check line plus a per-version list. On a healthy network every check on the summary reads green. A network label is stamped on every alert so testnet and mainnet cards are never confused. Runs on cron every 5 minutes on my oracle VPS.
- **Cross-platform oracle monitor** - Native Windows PowerShell port (`oracle-monitor.ps1`, zero dependencies) and macOS port (`oracle-monitor-macos.sh`, stock bash 3.2). Full logic parity with the Linux version. Both include a live watch-mode dashboard. Setup guide and config templates for each platform.
- **oracle-network-status.sh** (v1.8.4) - Gitter network status bot that posts automated oracle health summaries to the DigiDollar community channel once per day via the Matrix API. Reports quorum health, consensus price, MuSig2 signing status, DigiDollar deployment status, software-version adoption against the v9.26.6 Thaw Day minimum with release candidates shown as a separate testing tier, and stale/inactive operators with @ mention notifications. Dual-instance support for testnet + mainnet. Community-requested feature by shenger.
- **ORACLE_HARDENING_GUIDE.md** - Full VPS security hardening guide (1,000+ lines) covering SSH, UFW, Fail2Ban, kernel hardening, systemd, resource isolation, and OOM protection. Based on my live oracle setup, reboot-verified, soak-tested with 3 concurrent daemons.
- **HOME_ORACLE_HARDENING_GUIDE.md** - Home network security hardening guide (1,395 lines) for Linux, Windows, and macOS. Three tiers from essential to advanced - covers firewall, port forwarding, NTP time sync, router hardening, UPS, VLANs, and WireGuard. Community-requested by Aussie Epic.
- **Oracle VPS automation** - systemd services for auto-start on reboot (2 daemons, both on v9.26.7), simplified startup scripts (unencrypted oracle wallet, no manual unlock needed), cron-based monitoring with 12-hour health summaries, swap + systemd-oomd OOM protection, and VPS snapshot management for disaster recovery.
- **Mainnet seed peer** - I own the `dgbmaxi.com` domain with DNS pointed at my oracle VPS; `oracle.dgbmaxi.com:12024` is baked into DigiByte Core's mainnet chain parameters as a seed node (v9.26.2+).
- **avalon_temp_monitor.sh** - Temperature and health monitor for Canaan Avalon miners. Drops to Eco mode when the chips run hot, shuts the miner down as a last resort, and goes back to Standard once it cools. Also catches dead fans, hashboard faults, and crashes. Optional peak-heat window, manual Eco hold, and overnight-only schedule.
- **nerd_perf_watch.sh** - Finds NerdQAxe-family miners that are online but hashing below what their own frequency and core count should give, such as after a bad cold boot. One alert when it stays low, one when it recovers.
- **monitor_btc_stack.sh** - Start9 and DATUM Gateway probe that speaks real stratum to the gateway, so it catches outages a simple port check would miss.
- **Nightly mining summaries** - Fleet loggers and three daily Discord reports with hashrate, temps, uptime, shares, and best difficulty, plus power cost for the Avalon and live pool stats from GSS.
- **pivx-monitor.sh** (v1.2.0) - Watches a PIVX masternode and checks what the network sees, not just whether the process is running. Discord alerts for a dropped or silent masternode, a stuck chain, and reboots, plus one daily health card. Read-only.
- **vps-heartbeat.sh** (v1.0.0) - Dead-server alert for any Linux VPS through healthchecks.io. It covers the one failure a script on the server can't report itself.
- **ADAPT_TO_YOUR_NODE.md** - Guide for fitting these tools to another masternode, node, or oracle: what to check, what each tool can and can't tell you, and how to test alerts without touching your live node.

## Tech I Work With

- **Blockchains:** Bitcoin of course, there is no second best! Well... besides DigiByte 😄
- **Node History:** Full nodes, masternodes, and staking nodes across DigiByte, PIVX, Chainflip, SESH/Session/Oxen, FLUX, NRG, ScPrime (Xa-Miner), NULS, PIRL,  and sooo many others over the years, that's how you learn!
- **Community Governance:** Helium Network MCC (Manufacturer Compliance Committee): reviewed and approved IoT hotspot manufacturers for the HNT network.
- **Infrastructure:** Ubuntu Linux VPSes, systemd services, UFW firewalls, Fail2Ban, SSH hardening, sysctl tuning, systemd-oomd, cgroup resource isolation, DNS/domain management.
- **Scripting & DevOps:** Bash, PowerShell, cron automation, Discord webhook API integrations, Matrix/Gitter bot API, JSON parsing with jq, systemd service creation, health monitoring with state-machine alerting (anti-flap, cooldown, hysteresis), VPS security hardening, Linux server administration, cross-platform scripting (Linux/Windows/macOS).
- **Mining Hardware:** Started off with all types of GPU mining hardware in 2017, a variety of ASICs - Antminer S9, S17 Pro & S19, and now as 'Home Mining' has taken off and devices have advanced, I have an assorted collection of Canaan Avalon Series Miners, multiple NerdQAxe++ & NerdQX devices and many more...
- **Mining Software:** [GSS, GSS Miners and MIM by MMFP Solutions](https://mmfpsolutions.com/), Start9 OS, DATUM Gateway, ESP-Miner-NerdQAxePlus, AxeOS.
- **Bitcoin Node Software:** I currently run Bitcoin Core. I've also run and supported Bitcoin Knots and tested its features, and I still follow what the project is building and what its community is talking about. I like to understand how the two differ and keep up with both.
- **Certs:** MCSE, MCP, CompTIA A+, CompTIA Network+
- **Education:** Post-secondary Systems & Electronics Technology

## Find Me

| Platform | Link |
|----------|------|
| Gitter | digibyte-maxi in [#digidollar:gitter.im](https://app.gitter.im/#/room/#digidollar:gitter.im) |
| X / Twitter | [@BaumerCrypto2\_0](https://x.com/BaumerCrypto2_0) |
| TikTok | [@baumercrypto2.0](https://www.tiktok.com/@baumercrypto2.0) |
| YouTube | [@baumercrypto2.0](https://www.youtube.com/@baumercrypto2.0) |
