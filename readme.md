# 🔥 Password Security Suite v2.0 — RED/BLACK EDITION

<p align="center">
  <img src="screenshots/banner.png" alt="DecodeLabs Banner" width="800"/>
</p>

<p align="center">
  <b>Cryptographically Secure • Breach-Aware • NIST 2024 Compliant</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-blue?style=flat&logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/GUI-CustomTkinter-red?style=flat" alt="GUI"/>
  <img src="https://img.shields.io/badge/Security-cryptographic--grade-brightgreen?style=flat" alt="Security"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat" alt="License"/>
</p>

---



| Generator | Passphrase | Password Checker |
|:---------:|:----------:|:----------------:|
| ![Generator](screenshots/generator.png) | ![Passphrase](screenshots/passphrase.png) | ![Checker](screenshots/checker.png) |

| Batch Generator | History | Settings |
|:---------------:|:-------:|:--------:|
| ![Batch](screenshots/batch.png) | ![History](screenshots/history.png) | ![Settings](screenshots/settings.png) |

---

## 🧬 Features

- ⚡ **Cryptographic Random Password Generator** — Uses Python's `secrets` module (OS entropy source)
- 🔤 **Diceware-Style Passphrase Generator** — NIST 2024 compliant, with custom wordlist support
- 🛡 **Password Strength Checker** — Entropy calculation, pattern detection, crack-time estimation
- 🌐 **Breach Database Lookup** — HaveIBeenPwned k‑Anonymity API (password NEVER leaves your machine)
- 📦 **Batch Generator** — Generate up to 100 passwords, export to `.txt`/`.csv`
- 📜 **Password History** — Auto-saved to local SQLite database
- ⚙ **Customizable Settings** — Defaults, wordlist upload, character exclusions
- 🎨 **RED/BLACK Dark Theme** — Sleek customtkinter UI with glowing accents
- ⌨️ **Keyboard Shortcuts** — `F11` for fullscreen toggle

---

## 🧮 Entropy & Security

| Strength | Entropy | Crack Time (GPU Cluster) |
|----------|---------|--------------------------|
| Very Weak | < 40 bits | Seconds |
| Weak | 40–60 bits | Minutes to hours |
| Moderate | 60–80 bits | Days to months |
| **Strong** | **80–100 bits** | **Years to centuries** |
| Very Strong | > 100 bits | Millennia+ |

> 🔐 All generation uses `secrets.choice()` — suitable for cryptographic keys, API tokens, and production passwords.

---

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/DecodeLabs-PasswordSuite.git
cd DecodeLabs-PasswordSuite

# Install dependencies
pip install customtkinter

# Run
python password_suite.py