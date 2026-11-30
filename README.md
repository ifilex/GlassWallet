# 🛡️ GlassWallet & QuantBridge: Secure Web3 Trading Engine

## Overview
**GlassWallet** is a multi-chain, non-custodial environment and virtual machine designed to emulate a highly secure cold wallet. It was originally developed to provide an isolated layer of security for cryptocurrency management.

Today, GlassWallet serves as the **core infrastructure for [QuantBridge](https://quantbridge.app)**, a high-performance algorithmic trading terminal and Web3 DEX aggregator.

## 🚀 The QuantBridge Integration
The original GlassWallet concept has evolved into a full-fledged trading ecosystem. By integrating the DIV programming language and local LLM inference, GlassWallet now powers:

*   **QuantBridge Terminal:** A web-based trading interface that connects to DEXs (Hyperliquid, Uniswap, Orca) and CEX APIs (Binance).
*   **Virtual Machine (OVA):** For maximum security, the wallet and terminal can run inside an isolated VirtualBox environment (`G-Wallet 2.0`), protecting private keys from host OS malware.
*   **AI Risk Management:** Local LLMs (WebGL2) audit strategies and veto high-risk trades in real-time, all running 100% locally on the user's machine.

## 🔒 Security First (Non-Custodial)
We do not hold your funds. GlassWallet and QuantBridge are **non-custodial**. All private keys and API secrets are stored locally on your device. The Virtual Machine (OVA) provides an "air-gap" simulation, ensuring that even if your main OS is compromised, your trading environment remains secure.

## 🛠️ Three Working Modes
The environment adapts to your security needs:
1.  **Virtual Machine (Recommended):** Run the `.ova` file in VirtualBox. Perfect for high-value accounts and total isolation.
2.  **Real Mode (Browser Add-on):** For low-power computers. Connects directly via browser (lower security, use with caution).
3.  **Mobile Mode (In Development):** PWA integration to bring the secure wallet environment to Android and iOS devices.

## 🔗 Links
*   **Live Trading Terminal:** [https://quantbridge.app](https://quantbridge.app)
*   **WineBOX Ecosystem:** [https://winebox.cloud](https://winebox.cloud)
*   **DIV Studio:** [https://wxdiv.online](https://wxdiv.online)

---
*Built from scratch. Powered by WebAssembly, Local LLMs, and 20+ years of software engineering.*
