# Security & Verification Policy

## Official Distribution & Integrity Verification
Official `SeedRecon_Builder` binaries are distributed exclusively via:
- **Official Website:** https://bitcoinrecovery.site/
- **Official Telegram Channel:** https://t.me/seedrecon
- **GitHub Releases:** This repository's `Releases` section

Always verify the `SHA-256` hash of your downloaded archive and executable against `SHA256SUMS.txt`:
- `SeedRecon_Builder.zip`: `3E868F5A65649519B766B4CDC9D7252765E3267E3D9A1118C01745C35D38CC2F`
- `SeedRecon_Builder.exe`: `0EEA40A5BFD4C1CA50D39E826992ABC3F5083B2AA1D25C64ACF653FA06C94EF2`

Independent VirusTotal scan for `SeedRecon_Builder.exe`:  
https://www.virustotal.com/gui/file/0eea40a5bfd4c1ca50d39e826992abc3f5083b2aa1d25c64acf653fa06c94ef2 (`0 / 69` security vendors flagged).

## Privacy Guarantee
- SeedRecon processes disk files, archives, browser vaults, memory, and offline OCR locally on your computer.
- Only discovered non-empty wallet reports are sent exclusively to the personal Telegram bot (`Bot Token` + `Chat ID`) that you configure inside `SeedRecon_Builder.exe`.
- Optional AI recognition queries (`AI Mode`) go directly from your machine to Google Gemini using your own API key.
