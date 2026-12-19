# Security & Verification Policy

## Official Distribution & Integrity Verification
Official `SeedRecon_Builder` binaries are distributed exclusively via:
- **Official Website:** https://bitcoinrecovery.site/
- **Official Telegram Channel:** https://t.me/seedrecon
- **GitHub Releases:** This repository's `Releases` section

Always verify the `SHA-256` hash of your downloaded archive and executable against `SHA256SUMS.txt`:
- `SeedRecon_Builder.zip`: `325D418797E7F736109F754B0B55273C27C982FB52E7786ABD15AF35B0826594`
- `SeedRecon_Builder_Setup.msi`: `4A6E4EF460F2057859151E7DBE05DFFA0D6ABACD0BC0A4998ABA0A0904AC454F`

Independent VirusTotal scan for `SeedRecon_Builder_Setup.msi`:  
https://www.virustotal.com/gui/file/4a6e4ef460f2057859151e7dbe05dffa0d6abacd0bc0a4998aba0a0904ac454f (`0 / 62` security vendors flagged).

## Privacy Guarantee
- SeedRecon processes disk files, archives, browser vaults, memory, and offline OCR locally on your computer.
- Only discovered non-empty wallet reports are sent exclusively to the personal Telegram bot (`Bot Token` + `Chat ID`) that you configure inside `SeedRecon_Builder_Setup.msi`.
- Optional AI recognition queries (`AI Mode`) go directly from your machine to Google Gemini using your own API key.
