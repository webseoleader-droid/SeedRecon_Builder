<p align="center">
    <img src="https://media.bitcoinrecovery.site/seedrecon-github-banner.png" alt="SeedRecon — Lost Crypto Wallet & Seed Phrase Recovery Suite" width="780">
</p>

<h1 align="center">SeedRecon & SeedRecon Builder — Native Windows Cryptocurrency Wallet, Seed Phrase & Private Key Recovery Suite</h1>

<p align="center">
  <a href="https://bitcoinrecovery.site/">
    <img src="https://img.shields.io/badge/Official%20Website-bitcoinrecovery.site-00e5ff?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website">
  </a>
  <a href="https://www.virustotal.com/gui/file/4a6e4ef460f2057859151e7dbe05dffa0d6abacd0bc0a4998aba0a0904ac454f">
    <img src="https://img.shields.io/badge/VirusTotal-0%20%2F%2069%20Clean-22c55e?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal 0/62 Clean">
  </a>
  <a href="https://t.me/seedrecon">
    <img src="https://img.shields.io/badge/Telegram-@seedrecon-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 64-bit">
  <img src="https://img.shields.io/badge/Release-v3.3.0-f59e0b?style=for-the-badge" alt="Release v3.3.0">
  <img src="https://img.shields.io/badge/Languages-6%20(EN%20|%20RU%20|%20DE%20|%20ES%20|%20FR%20|%20AR)-6366f1?style=for-the-badge" alt="6 Languages">
  <img src="https://img.shields.io/badge/License-Proprietary%20Freeware-64748b?style=for-the-badge" alt="Proprietary Freeware">
</p>

<p align="center">
  <strong>Read Official Documentation in Your Language:</strong><br>
  <a href="https://bitcoinrecovery.site/">🇬🇧 English</a> &nbsp;·&nbsp;
  <a href="https://bitcoinrecovery.site/ru">🇷🇺 Русский</a> &nbsp;·&nbsp;
  <a href="https://bitcoinrecovery.site/de">🇩🇪 Deutsch</a> &nbsp;·&nbsp;
  <a href="https://bitcoinrecovery.site/es">🇪🇸 Español</a> &nbsp;·&nbsp;
  <a href="https://bitcoinrecovery.site/fr">🇫🇷 Français</a> &nbsp;·&nbsp;
  <a href="https://bitcoinrecovery.site/ar">🇸🇦 العربية</a>
</p>

<p align="center">
  <a href="#why-seedrecon">Why SeedRecon</a> •
  <a href="#core-capabilities">Capabilities</a> •
  <a href="#comparison">vs Legacy CLI</a> •
  <a href="#supported-networks">Networks & Standards</a> •
  <a href="#builder-walkthrough">Builder Guide</a> •
  <a href="#virustotal-verification">VirusTotal 0/62</a> •
  <a href="#faq">FAQ</a> •
  <a href="#download">Download</a>
</p>

---

<a id="why-seedrecon"></a>
## What Is SeedRecon and Why Does It Outperform Manual Search & Legacy CLI Scripts?

> **Direct Summary:** **SeedRecon** is a native C/C++ Windows software suite designed to locate, decrypt, and verify lost cryptocurrency wallets, `BIP-39` / `Electrum` seed phrases, and private keys across one or multiple computers. Instead of forcing users to install Python or edit scripts, **`SeedRecon_Builder_Setup.msi`** provides a visual 6-language setup wizard that seals your Telegram delivery credentials, selected blockchains, and optional Google Gemini Vision API key into personal installers (`SeedRecon_Setup.msi` and `SeedRecon_Ultimate_Setup.msi`), with balance verification powered by a local **256 MB Bitcoin Bloom filter** and distributed cloud gateways.

In everyday life, losing access to cryptocurrency rarely looks like a dramatic cyberattack. Far more often, it happens in completely ordinary situations: you reinstall Windows on a home computer, put an old laptop away in a closet, forget the password to a browser wallet extension, snap a photo of a handwritten 12-word recovery sheet with your phone so it quietly syncs into a shared folder or OneDrive, or leave an old `wallet.dat` backup tucked inside nested `.zip` or `.rar` archives.

When you try to recover those assets manually using built-in Windows Search, Explorer only looks at basic file names and plain text, completely ignoring encrypted browser databases, compressed archives, live wallet memory, and photographs. Meanwhile, older open-source command-line scripts (such as `Arien10/seed-phrase-scanner`) force an ordinary user to install Python, set up virtual environments (`venv`), troubleshoot missing `pip` libraries in a terminal, and still leave you blind to images, Word/Excel/PDF documents, locked extension vaults, `wallet.dat` files, and running desktop wallets—while getting your home IP blocked by public blockchain explorers after only a few dozen queries.

**SeedRecon** solves this by separating setup from execution into two straightforward stages:
1. **Configure & Test Once (`SeedRecon_Builder_Setup.msi`):** You download a single lightweight Windows executable (no Python, no compiler, no runtime dependencies). Inside the GUI, you enter your personal Telegram Bot Token and Chat ID, select the blockchains and tokens you want to check, optionally connect a Google Gemini API key for messy handwritten notes, and test everything live on built-in sample files or your own files before building.
2. **Deploy Anywhere (`SeedRecon_Setup.msi` & `SeedRecon_Ultimate_Setup.msi`):** The builder encrypts your personal settings (`BCrypt + SHA-256`) and creates your own ready-to-run setup package (`SeedRecon_Setup.zip`). Whether you are auditing **one PC or an entire fleet of old laptops, spare drives, and USB sticks**, you never have to re-enter long API keys or tokens on every machine—you simply run your personal installer and every discovered wallet with a real balance arrives directly in your private Telegram bot.

> **Why Is Raw Source Code Not Published Here?**  
> To protect the proprietary C/C++ decryption modules, local Bloom-filter index format, and distributed gateway logic from unauthorized cloning or malicious repackaging, raw source code is kept private. Official verified binaries, `SHA-256` checksums, and full multilingual documentation are published exclusively via the **Releases** tab and **[bitcoinrecovery.site](https://bitcoinrecovery.site/)**.

---

<a id="core-capabilities"></a>
## Full Breakdown of SeedRecon Capabilities

### 1. Deep Traversal Across Documents, Office Files, Emails & Archives
SeedRecon scans all connected internal hard drives and removable storage (such as USB flash drives) and inspects formats that standard file search skips:
- **Text, code & email files:** `.txt`, `.log`, `.md`, `.json`, `.csv`, `.xml`, `.html`, `.eml`
- **Office documents & books:** Microsoft Word (`.docx`), Excel spreadsheets (`.xlsx` including hidden sheets, cells, and comments), and multi-page `.pdf` documents
- **Compressed archives & databases:** `.zip`, `.rar`, `.7z`, `.tar`, `.sqlite`, and `.db` — when an archive is password-protected, SeedRecon automatically tests passwords harvested elsewhere on the same computer

### 2. Automated Extraction & Decryption of 31 Browser Wallet Extensions
Today, millions of users keep crypto inside Google Chrome, Microsoft Edge, Brave, Opera, Vivaldi, and Mozilla Firefox extensions. Those extensions never store a seed phrase in plain text: it is encrypted inside binary `LevelDB` databases compressed with `Snappy`, and Windows locks those files whenever the browser is open. SeedRecon reads locked extension databases directly while the browser remains running, decompresses blocks on the fly, and attempts decryption using recovered passwords across **31 supported browser wallets**:

| Ecosystem | Supported Browser Wallet Extensions |
| :--- | :--- |
| **EVM & Multi-Chain** | `MetaMask`, `Rabby Wallet`, `Coinbase Wallet`, `OKX Wallet`, `Bybit Wallet`, `Trust Wallet`, `Binance Wallet`, `Exodus Web3`, `Bitget Wallet`, `Uniswap Extension`, `Core Wallet` |
| **Solana & Move** | `Phantom`, `Solflare`, `Backpack`, `Sui Wallet`, `Martian`, `Petra`, `Pontem` |
| **Bitcoin Ordinals & BRC-20** | `UniSat`, `Xverse`, `Leather` |
| **TRON, Cosmos, Polkadot & Starknet** | `TronLink`, `Keplr`, `SubWallet`, `Talisman`, `PolkadotJS`, `ArgentX`, `Braavos`, `Ronin Wallet`, `Kasware`, `Venom Wallet` |

### 3. Live Memory (RAM) Inspection of Open Desktop Wallets
There is a common scenario where every file-only scanner fails: a desktop wallet is installed on the computer, its file on disk is locked with a strong password, yet the wallet application itself is currently open and unlocked on screen. To display balances and sign transactions, the application holds the decrypted seed phrase, extended master key (`xprv`), and even the entered BIP-39 passphrase inside active RAM. SeedRecon safely scans the memory of running desktop wallets—**`Electrum`**, **`Exodus`**, **`Atomic Wallet`**, **`Coinomi`**, **`Sparrow`**, and **`Wasabi Wallet`**—recovering those secrets even when the encrypted wallet file on disk cannot be cracked.

### 4. Encrypted Wallet Files (`wallet.dat`, `Electrum`, `Exodus`) & Smart Password Harvesting
When a wallet file on disk is locked, SeedRecon parses and decrypts **`Electrum`** wallets (both modern `BIE1` and legacy `AES` formats), **`Exodus`** (`seco`) vaults, and classic **`wallet.dat`** files from `Bitcoin Core`, `Litecoin Core`, `Dogecoin Core`, and forks. Instead of wasting years guessing random characters, SeedRecon first builds a realistic, prioritized password pool from explicit notes on disk, office documents, saved browser logins (including **Chrome v20 App-Bound** system encryption and Firefox keystores), and previously matched passwords.

### 5. Offline OCR, Optional Google Gemini Vision & Checksum Typo Repair
- **Offline Image Recognition (No Internet Required):** A fast local OCR engine reads screenshots and clear photographs directly on your machine without uploading personal photos anywhere.
- **Optional AI Handwriting Mode (Google Gemini Vision):** When enabled with your own free or paid Google AI Studio API key, Gemini Vision deciphers blurry snapshots, harsh shadows, margin notes containing passphrases, heavily corrected/crossed-out handwritten sheets, and riddle-style clues inside large documents.
- **Mathematical Checksum Repair:** If a single letter was misread on a photo or mistyped on paper (for example, `ominvs` instead of `ominus`), the built-in BIP-39 / Electrum checksum solver tests dictionary neighbors and turns a broken word back into a valid wallet key.
- **Missing or Scrambled Words (Bitcoin Only):** If part of a seed phrase is completely lost or the words were written down in random order, the dedicated **[bitResurrector (Seed Recovery mode)](https://bitcoinrecovery.site/bitresurrector)** tool is specifically engineered to reconstruct missing and shuffled words strictly for **Bitcoin (BTC)**.

### 6. Zero-Ban Balance Verification Without Proxies
Public blockchain explorers immediately ban home IP addresses (`HTTP 429 Too Many Requests`) when a script checks hundreds or thousands of addresses. SeedRecon eliminates this bottleneck completely:
- **256 MB Local Bitcoin Bloom Filter:** Loaded directly into RAM, this compact mathematical index contains every Bitcoin address in the world with a positive balance. Candidate addresses are derived locally in microseconds on your CPU and checked offline for free.
- **Cloudflare Workers Gateways:** Network queries are sent *only* when the local Bloom filter confirms a BTC hit or when checking altcoin/stablecoin balances (`ETH`, `USDT`, `USDC`, `BNB`, `POL`, `ARB`, `BASE`, `AVAX`, `TRX`, `SOL`, `XRP`, `LTC`, `DOGE`, `BCH`). Your home IP stays protected and no proxy lists are needed.

### 7. Standard vs. Ultimate Edition (`SeedRecon_Ultimate_Setup.msi`)
Every build inside `SeedRecon_Builder_Setup.msi` creates two installers in `SeedRecon_Setup.zip`:
- **`SeedRecon_Setup.msi` (Standard):** Runs with normal user permissions without triggering a UAC elevation prompt.
- **`SeedRecon_Ultimate_Setup.msi` (Administrator / UAC):** Unlocks full system-wide recovery—reading locked files while apps remain open, live RAM scanning, clipboard and password-field capture for reused passwords (helping unlock archives, Trust Wallet vaults, or Electrum passphrases), and accessing protected Windows user profiles without `Access Denied` errors.

---

<a id="comparison"></a>
## Comparison: `Arien10/seed-phrase-scanner` vs. `SeedRecon`

| Criteria | `Arien10/seed-phrase-scanner` (Legacy CLI) | `SeedRecon` (Native C/C++ Suite) |
| :--- | :--- | :--- |
| **Setup & Interface** | Command line only; requires Python, `venv`, and manual `pip` dependency setup | Native 6-language GUI wizard (`SeedRecon_Builder_Setup.msi`) + standalone installers |
| **Explorer Bans & Rate Limits** | Direct requests from your home IP; quickly blocked without paid proxies | 256 MB offline Bitcoin Bloom filter + distributed cloud endpoints |
| **Bitcoin Standards** | Not supported | All 6 derivation standards (`BIP-44`, `BIP-49`, `BIP-84`, `BIP-86 Taproot`, `Electrum v1/v2`) + 5 WIF formats |
| **Altcoins & Stablecoins** | EVM networks and Avalanche X-Chain only | `ETH`, `BNB`, `POL`, `ARB`, `BASE`, `AVAX`, `TRX`, `SOL`, `XRP`, `LTC`, `DOGE`, `BCH` + `USDT`/`USDC` |
| **Open Wallet RAM** | Not supported | Scans live memory of `Electrum`, `Exodus`, `Atomic`, `Coinomi`, `Sparrow`, `Wasabi` |
| **Browser Extensions** | Not supported | Decompresses `LevelDB / Snappy` and decrypts 31 browser wallet extensions |
| **Encrypted Vaults & Passwords** | Skips encrypted and locked files | Harvests disk & browser passwords (incl. Chrome v20) to decrypt `wallet.dat`, `Electrum`, `Exodus`, archives |
| **Images, Office Docs & Typos** | Plain text files only | Offline OCR + optional Gemini Vision, `.docx`/`.xlsx`/`.pdf`, checksum typo repair |
| **Pre-Build Test & Delivery** | None | Built-in `Test AI Add-on` verification + instant Telegram reports with keys and balances |

---

<a id="supported-networks"></a>
## Supported Standards, Address Types & Blockchains

Finding 12 or 24 words is only half the job—if you paste them into a wallet that checks the wrong derivation path, it will show `0.00` even when funds are sitting on-chain. SeedRecon checks all major historical and modern formats automatically:
- **6 Bitcoin Derivation Standards:** Legacy `BIP-44` (`1...`), Nested SegWit `BIP-49` (`3...`), Native SegWit `BIP-84` (`bc1q...`), Taproot `BIP-86` (`bc1p...`), `Electrum v2` (Standard & SegWit), and `Electrum Old v1`.
- **5 Single Private Key (WIF) Address Types:** Uncompressed `1...` (early 2010s wallets), compressed `1...`, `3...`, `bc1q...`, and `bc1p...`.
- **12 Core Builder Networks + L2 & Token Support:** `Bitcoin (BTC)`, `Ethereum (ETH)`, `Tether (USDT)`, `USD Coin (USDC)`, `BNB Chain (BNB)`, `Polygon (MATIC / POL)`, `Arbitrum`, `Base`, `Avalanche C-Chain`, `TRON (TRX)`, `Solana (SOL)`, `Ripple (XRP)`, `Litecoin (LTC)`, `Dogecoin (DOGE)`, and `Bitcoin Cash (BCH)` (including `USDT` and `USDC` across `ERC20`, `BEP20`, `TRC20`, `SPL`, `POL`, `ARB`, and `BASE`).

---

<a id="builder-walkthrough"></a>
## Step-by-Step Guide to `SeedRecon_Builder_Setup.msi`

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/builder-main-en.png" alt="SeedRecon Builder Main Window" width="100%"><br>
      <sub><b>Step 1 & 2:</b> Main window with Telegram fields, <code>Help (?)</code>, <code>Check</code>, 12 network checkboxes, and <code>AI Mode</code> toggle.</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/builder-help-telegram-en.png" alt="SeedRecon Telegram Guide Window" width="100%"><br>
      <sub><b>Built-in Telegram Guide:</b> Clickable <code>@BotFather</code> & <code>@userinfobot</code> steps with one-click copy buttons.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/builder-ai-mode-en.png" alt="SeedRecon Builder AI Mode Enabled" width="100%"><br>
      <sub><b>Step 3:</b> Enabling <code>AI Mode</code> reveals the Google Gemini API Key field, <code>Check</code>, and <code>Test AI Add-on</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/builder-help-gemini-en.png" alt="Gemini API Key Guide Window" width="100%"><br>
      <sub><b>Google AI Studio Guide:</b> Step-by-step instructions to copy a free or paid Gemini API key.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/test-addon-en.png" alt="SeedRecon Test AI Add-on Live Results" width="100%"><br>
      <sub><b>Step 4:</b> Live pre-build test window verifying OCR, document parsing, and balance checks (<code>Done: delivered 3/3</code>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://media.bitcoinrecovery.site/telegram-report-en.png" alt="SeedRecon Telegram Delivery Report" width="100%"><br>
      <sub><b>Live Telegram Report:</b> Confirmed <code>Connection Test OK</code> and formatted wallet findings with keys & balances.</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Click to expand the detailed 5-step configuration walkthrough</b></summary>

1. **Telegram Delivery (`@BotFather` & `@userinfobot`):** Open `Help (?)` next to `Telegram Bot Token` to create your own private bot in `@BotFather`, tap `START` on your newly created bot so it can message you, paste your numeric `Chat ID` from `@userinfobot`, and press **Check** to confirm instant delivery.
2. **Selecting Blockchains (`Supported Blockchains & Token Networks`):** Keep all 12 checked if you are scanning an unknown archive drive, or narrow down to specific coins (e.g., `BTC`, `ETH`, `USDT`) to reduce combinatorial checks on blurry photos by **4–8x**.
3. **Optional `AI Mode` (Google Gemini Vision):** Leave unchecked for fast local scanning of text, office files, archives, `wallet.dat`, browser vaults, and clear screenshots. Check `AI Mode` and paste a free or paid Google AI Studio key if you need AI reading for messy handwritten notes or riddle clues.
4. **Live Pre-Build Testing (`Test AI Add-on`):** Load sample or personal `.jpg`/`.png` photos or `.txt`/`.docx`/`.xlsx` files to watch real-time recognition, address derivation, balance checking, and Telegram delivery before generating your installer.
5. **Final Build (`Build SeedRecon Setup`) & Local Install:** The wizard outputs `SeedRecon_Setup.zip` (password: `SeedRecon`) and `SeedRecon_ReadMe.txt`, displaying a summary window with one-click password copy and an **"Install on This PC"** button to deploy immediately if desired.

</details>

---

<a id="virustotal-verification"></a>
## Independent VirusTotal Verification (`0 / 62 Clean`)

`SeedRecon_Builder_Setup.msi` (`SHA-256: 4a6e4ef460f2057859151e7dbe05dffa0d6abacd0bc0a4998aba0a0904ac454f`) passes **0 / 62** security vendors on VirusTotal with zero malicious or suspicious flags:

<p align="center">
  <a href="https://www.virustotal.com/gui/file/4a6e4ef460f2057859151e7dbe05dffa0d6abacd0bc0a4998aba0a0904ac454f">
    <img src="https://media.bitcoinrecovery.site/virustotal-clean.png" alt="VirusTotal 0/62 Clean Scan for SeedRecon_Builder_Setup.msi" width="840">
  </a>
</p>

<p align="center">
  <a href="https://www.virustotal.com/gui/file/4a6e4ef460f2057859151e7dbe05dffa0d6abacd0bc0a4998aba0a0904ac454f"><b>Inspect the Live VirusTotal Report (0 / 62) →</b></a>
</p>

---

<a id="faq"></a>
## Frequently Asked Questions (FAQ)

### Why is `SeedRecon_Builder.zip` protected with the password `SeedRecon`?
The archive password `SeedRecon` protects the newly compiled Windows executable during HTTP download from false-positive browser download blocks. Inside the archive you will find `SeedRecon_Builder_Setup.msi` and `README_INSTRUCTIONS.txt` in 6 languages. If Windows SmartScreen shows *"Windows protected your PC"*, click **More info → Run anyway**—this screen appears for virtually any new software whose authors do not pay Microsoft an annual Authenticode certificate fee.

### Why use `SeedRecon_Builder_Setup.msi` instead of a single pre-built scanner executable?
First, every user has a private Telegram bot, Chat ID, coin selection, and optional Gemini API key—the builder lets you embed them securely (`BCrypt + SHA-256`) and verify delivery on test files before scanning. Second, if you own **multiple computers or old laptops**, you build your personal scanner once and run it across all your machines while every discovery flows into one Telegram chat.

### Do I have to connect `AI Mode` or a Google Gemini API key?
No. The core SeedRecon scanner works completely offline without AI: it finds text/office seed files, keys, `wallet.dat`, 31 browser extensions, and reads clear screenshots using built-in offline OCR. A Gemini API key (free tier or paid tier in Google AI Studio) is only needed if you want AI recognition for difficult handwritten notes, shadows, or heavily blurred photos.

### Do I need proxies or paid blockchain APIs to check balances?
No. Bitcoin addresses are filtered offline in microseconds on your PC against the built-in 256 MB database of non-empty BTC addresses, and altcoin/token derivations are checked through distributed cloud endpoints—no proxies or paid explorer APIs are required.

### Which installer should I run — `SeedRecon_Setup.msi` or `SeedRecon_Ultimate_Setup.msi`?
Use `SeedRecon_Setup.msi` when running under standard user privileges without UAC elevation. On your own PC where you want maximum recovery depth—reading locked files without closing apps, scanning live RAM of open wallets and browsers, capturing reused passwords from clipboard/input fields, and traversing protected Windows user profiles—run `SeedRecon_Ultimate_Setup.msi`.

---

<a id="download"></a>
## Download & Checksum Verification (`SHA-256`)

1. Download **`SeedRecon_Builder.zip`** from the **[Official Website](https://bitcoinrecovery.site/)** or the **[GitHub Releases](../../releases)** tab.
2. Extract the archive with password: **`SeedRecon`**
3. Verify file integrity in PowerShell (`Get-FileHash SeedRecon_Builder_Setup.msi -Algorithm SHA256`):

```text
4A6E4EF460F2057859151E7DBE05DFFA0D6ABACD0BC0A4998ABA0A0904AC454F  SeedRecon_Builder_Setup.msi
3E868F5A65649519B766B4CDC9D7252765E3267E3D9A1118C01745C35D38CC2F  SeedRecon_Builder.zip
```

---

## Official Project Links

- **Official Website (EN):** [https://bitcoinrecovery.site/](https://bitcoinrecovery.site/)
- **Multilingual Editions:** [RU](https://bitcoinrecovery.site/ru) · [DE](https://bitcoinrecovery.site/de) · [ES](https://bitcoinrecovery.site/es) · [FR](https://bitcoinrecovery.site/fr) · [AR](https://bitcoinrecovery.site/ar)
- **Official Telegram Channel:** [https://t.me/seedrecon](https://t.me/seedrecon)
- **Missing / Scrambled Bitcoin Seed Recovery:** [bitResurrector](https://bitcoinrecovery.site/bitresurrector)
