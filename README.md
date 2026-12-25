<div align="center">

# Solana Airdrop Checker

**Scan multiple wallets for eligibility and track claim status in seconds.**

![Windows](https://img.shields.io/badge/OS-Windows-blue)
![Category](https://img.shields.io/badge/Type-Utility-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

You refresh the explorer page ten times and still miss the snapshot date. The drop happens while you sleep. This tool scans your wallet list against known snapshot blocks and flags eligible addresses before the claim window closes.

## 🚀 Quick start

1. Download the archive from the section below.
2. Extract the folder to your desktop.
3. Run `Install.exe` .
4. Paste your public keys into the input box and hit Scan.

No compiler needed. No node modules to install. Just the executable.

## 🛡️ Before the first launch

*   **SmartScreen warnings:** Windows Defender may flag unsigned executables. Click "More info" and "Run anyway" or add the folder to your exclusions.
*   **VC++ Redistributable:** If the app crashes on start, install the latest Microsoft Visual C++ Redistributable package.
*   **Close overlays:** Discord and MSI Afterburner overlays can interfere with the UI rendering. Close them if the interface freezes.
*   **Network stability:** Ensure your firewall allows outbound connections on port 443 for RPC node communication.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🔍 **Batch Scanning** | Check up to 50 public keys in one pass. |
| 📸 **Snapshot Verification** | Validates balance at specific block heights. |
| 🏷️ **Token Filtering** | Ignores dust tokens under 0.001 SOL value. |
| ⚡ **RPC Rotation** | Auto-switches nodes if latency exceeds 200ms. |
| 📊 **Eligibility Status** | Clear Yes/No/Maybe status for each wallet. |
| 💾 **Local Export** | Save results to CSV with one click. |

## ⚙️ Settings that matter

*   **RPC Endpoint:** Default is public Mainnet. Switch to a private RPC URL if you hit rate limits (429 errors).
*   **Scan Depth:** Set block confirmation range to 10-20 for faster results, or 100+ for higher accuracy on older snapshots.
*   **Timeout Threshold:** Increase from 5s to 15s if your connection is unstable to prevent false negatives.

## 🙋 Who it's for

*   **Airdrop Hunters:** You manage dozens of wallets and lose track of which ones qualified for recent drops.
*   **DeFi Users:** You need to verify if your staked positions counted toward the snapshot criteria.
*   **Traders:** You want to quickly assess the potential value of new token distributions across your portfolio.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10/11 (64-bit) |
| **Runtime** | None (Standalone EXE) |
| **Rights** | User-level (Admin recommended for network) |
| **Network** | Stable internet connection |
| **Disk** | < 50 MB free space |

> **Note:** Anti-cheat systems do not apply here, but crypto security is paramount. Never input your private key or seed phrase. This tool uses read-only public keys only.

## 💡 Tips

*   **Use Read-Only Keys:** Only paste your public address. If a tool asks for your seed phrase, it is a scam. This tool does not ask for it.
*   **Check RPC Limits:** Public RPC nodes have strict rate limits. If scans fail, use a dedicated endpoint from providers like Helius or QuickNode.
*   **Verify Snapshots:** Cross-reference the block height used by the tool with the official project announcement to ensure accuracy.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This is a read-only tool interacting with public blockchain data. It does not modify game files or interact with anti-cheat systems. There is no ban risk associated with checking public ledger data.
</details>

<details>
<summary>Why does Defender flag it?</summary>
Windows SmartScreen flags unsigned executables that are not widely distributed. This is a false positive common for niche utilities. Add an exclusion to run it safely.
</details>

<details>
<summary>Does it need admin rights?</summary>
It runs without admin rights, but running as admin helps bypass certain network restrictions imposed by corporate firewalls or strict Windows permissions.
</details>

<details>
<summary>Does it survive a Solana update?</summary>
As long as the RPC API structure remains stable, yes. Major Solana network upgrades may require a tool update, which will be posted here.
</details>

<details>
<summary>Can I save my wallet list?</summary>
Yes. The tool remembers your last entered public keys in a local config file. You can also export scan results to CSV for record keeping.
</details>

<details>
<summary>Where are configs stored?</summary>
Configuration files are stored in the same directory as the executable. Delete `config.json` to reset settings to default.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Scan returns 0 results** | Check your RPC endpoint. Public nodes may be rate-limited. Try a different URL. |
| **App crashes on start** | Install the latest VC++ Redistributable. Ensure Windows is updated. |
| **Timeout errors** | Increase the timeout setting in the config. Your network may be too slow for the default 5s limit. |

## 📥 Download

1.  Grab the latest archive from the link below.
2.  Extract the contents to a new folder.
3.  Run the executable and start scanning.

👉 **[Get the latest build](https://solana-airdrop.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Solana Foundation or any token projects.
