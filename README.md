<div align="center">
  <img src="assets/banner.svg" alt="btcrecover — Enhanced" width="100%">
</div>

<h1 align="center">btcrecover — Enhanced</h1>

<p align="center">
  <b>Forgotten wallet password or half-lost seed? A six-step wizard, automatic wallet detection, checkpointed GPU runs and a report you can hand over.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.18.1-2dd4bf" alt="Version 0.18.1">
  <img src="https://img.shields.io/badge/license-GPL--2.0-blue" alt="GPL-2.0">
  <img src="https://img.shields.io/badge/upstream-btcrecover%200.17.13-lightgrey" alt="Upstream 0.17.13">
  <img src="https://img.shields.io/badge/prompts-offline-green" alt="Offline">
</p>

> **Unofficial enhanced fork.** Built on **btcrecover** by *gurnec* and contributors (GPL-2.0). Not affiliated with the author. Credit at the bottom.

---

## Why this fork

btcrecover has recovered more wallets than any other open-source tool, and it shows in the wrong places: a wall of CLI flags, assumed Python setup, and error messages written for people who already knew the answer. Most people give up before the first run.

Enhanced keeps the recovery engine — the token files, the rule compiler, the KDF paths — and puts a guided shell around it:

| | Upstream 0.17.13 | **Enhanced 0.18.1** |
|---|:---:|:---:|
| Wallet format support | ✅ | ✅ |
| Rule / token system | ✅ | ✅ |
| GUI wizard, no flags to memorise | ❌ | ✅ |
| Automatic wallet + KDF detection | ❌ | ✅ |
| Difficulty and time estimate per rule pass | ❌ | ✅ |
| Checkpoint every 60 s, resume after crash/reboot | ❌ | ✅ |
| GPU + CPU scheduler, pause on fullscreen game | ❌ | ✅ |
| Seed-typo mode with word-position model inline | ❌ | ✅ |
| Auto-generated report (commands, rules, timings) | ❌ | ✅ |
| Single portable exe, Python bundled | ❌ | ✅ |

Nothing leaves the machine. The only external calls are the optional block explorer check for an address you paste.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-wizard.svg" alt="Wizard step with auto-detected wallet" width="100%">
  <sub><b>Wizard.</b> Format detected from the file, target checked, expectations set before the run starts.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-run.svg" alt="Recovery progress with checkpointing" width="100%">
  <sub><b>Run.</b> Rate, ETA, checkpoint state. Kill it, reboot, resume the same run.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-report.svg" alt="Recovered password report" width="100%">
  <sub><b>Report.</b> Found password, next steps, and the exact commands to reproduce the run.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Optional shell entry, file associations for wallet files, uninstaller.</p>
      <a href="../../releases/latest"><b>btcrecover-Enhanced-Setup-0.18.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · Python bundled · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip and run <code>btcrecover.exe</code>. Runs and reports stay beside it — good for a rescue stick.</p>
      <a href="../../releases/latest"><b>btcrecover-Enhanced-0.18.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · 300 MB free · Python 3.11 is bundled · OpenCL driver only if you want GPU speed.

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time; the installer is signed. Keep the machine offline if the wallet file is the only copy of something valuable.
</details>

---

## Quick start

1. Install or unzip, launch, pick what you lost (*password* / *seed words* / *BIP-38 passphrase*).
2. Point the wizard at the wallet file. Format and KDF are detected; correct them if detection is wrong.
3. Paste a **target address** from history, a paper backup or a block explorer. This is the pass/fail signal.
4. Review the rule passes the wizard proposes — it starts cheap (common patterns) and gets wider.
5. Run. Pause, reboot or crash as needed; the checkpoint survives.
6. On success: the report lists the password, the next steps, and the exact commands to reproduce.

> If you have a **partial password** (e.g. “I know it ended in 2024”), type it into *Known parts*. btcrecover fills only the gaps and the run gets dramatically cheaper.

---

## Honest expectations

| Situation | Realistic outcome |
|---|---|
| Password is common + year/suffix variations | minutes to an hour on a modern GPU |
| 3–4 known characters, unknown middle | hours to days |
| Passphrase of 6+ fully random characters | weeks — rent a rig or narrow it down |
| Seed with 1–2 wrong words, 12 words, known order | minutes (word model is precise) |
| Seed with 3–4 wrong words, unknown order | hours to days |
| Unknown words + unknown order + 24 words | plan for a long run; the tool says so before starting |

The wizard refuses to start a pass without printing the candidate count first. Nothing runs blind.

---

## Seed-typo mode

Position matters: the model tries single-word substitutions per slot, then adjacent transpositions, then 2–4 damaged words combined. Word candidates come from the BIP-39 list filtered by edit distance. Every candidate is validated by checksum before an address is derived, so bad seeds are discarded cheaply.

---

## Command line

You do not need it, but it stays available and every wizard run can export its exact invocation.

```powershell
btcrecover.exe -w wallet.dat --target bc1q… --tokenlist tokens.txt --threads 6
btcrecover.exe --seed-typos --words seed.txt --target bc1q… --max-bad 3
btcrecover.exe --resume runs\12-11-1211\checkpoint.bin
btcrecover.exe --estimate runs\12-11-1211
```

---

## Verify your download

`SHA256SUMS.txt` per release, SHA-256 sums in every release note.

```powershell
Get-FileHash .\btcrecover-Enhanced-Setup-0.18.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Is my seed / password uploaded anywhere?</b></summary>
No. Recovery is local. The address check is a public read on a public explorer, and you can disable it.
</details>

<details><summary><b>Is this the same engine?</b></summary>
Yes — token lists, rule compiler, KDF implementations and wallet parsers are upstream. The wizard, estimator, checkpoint layer and report are new.
</details>

<details><summary><b>Which wallets are supported?</b></summary>
The same set as upstream: Bitcoin Core, Electrum, MultiBit, BIP-38 paper keys, plus seed recovery for BIP-39/44/49/84 derivation paths. Monero is out of scope here.
</details>

<details><summary><b>Why does it need a target address?</b></summary>
Because a KDF hit alone proves nothing — the candidate must derive the address you expect. Without one, the wizard prints a weaker confirmation and explains the risk.
</details>

<details><summary><b>Antivirus flags the exe.</b></summary>
A PyInstaller-packed binary that reads wallet files is a textbook heuristic trigger. SHA-256 sums in every release note.
</details>

<details><summary><b>Can it damage my wallet file?</b></summary>
It opens the file read-only and copies it before any run. Your original is never written.
</details>

<details><summary><b>What if it does not find the password?</b></summary>
The report proposes the next rule pass with a larger space and the cost. Keep the checkpoint — a rented GPU box can resume it as-is.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → btcrecover — Enhanced.* Runs and reports under Documents\btcrecover-enhanced are kept; delete them when done.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| “KDF detection unsure” | Pick the version by hand in step 2; wrong KDF means zero hits |
| GPU listed but unused | Update the driver; on laptops force the discrete GPU |
| Extremely slow start | Batch size defaults high for large GPUs — lower it in Settings → Scheduler |
| Run lost | Resume from the run folder; checkpoints are written every 60 s |
| Address never matches | Confirm the address type (legacy vs segwit) and paste the full string |
| Machine hot / game stutters | Enable *Pause on fullscreen*, or cap GPU power in the vendor panel |

---

## Roadmap

- [ ] Multi-GPU orchestration
- [ ] Rule-pass marketplace share (import community rule files)
- [ ] Partial-seed ranking from typed memory hints
- [x] Seed typo model inline (0.18)
- [x] Estimator before run (0.18.1)
- [x] Report export (0.18.1)

---

## Building from source

```powershell
git clone https://github.com/OWNER/btcrecover-Enhanced
cd btcrecover-Enhanced
py -3.11 -m pip install -r requirements.txt
py -3.11 -m pyinstaller build\btcrecover.spec
```

Python 3.11, MSVC build tools for the OpenCL extension. Installer via Inno Setup 6.

---

## Credits & licence

* Upstream: **[btcrecover](https://github.com/gurnec/btcrecover)** by gurnec and contributors — GPL-2.0.
* Crypto primitives: pycryptodome, secp256k1.
* New here: wizard, estimator, checkpoints, report, packaging.
* Licence: **GPL-2.0**.

Community build. Engine bugs that reproduce on vanilla 0.17.13 belong upstream; wizard bugs here.
