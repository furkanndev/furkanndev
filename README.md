<div align="center">
  <img src="https://raw.githubusercontent.com/furkanndev/furkanndev/main/assets/header.svg?v=selma" width="100%" alt="Furkan Gültekin — Software Developer & Desktop Architect" />
</div>

<div align="center">

  <p align="center">
    <a href="#00-dispatch"><code>00 · DISPATCH</code></a> &bull;
    <a href="#01-currently"><code>01 · CURRENTLY</code></a> &bull;
    <a href="#02-flagships"><code>02 · FLAGSHIPS</code></a> &bull;
    <a href="#03-works"><code>03 · WORKS</code></a> &bull;
    <a href="#04-stack"><code>04 · STACK</code></a> &bull;
    <a href="#05-telemetry"><code>05 · TELEMETRY</code></a> &bull;
    <a href="#06-contact"><code>06 · CONTACT</code></a>
  </p>

</div>

<div align="center">
  <sub>
    <!-- BROADCAST_TAPE:START -->
    <code>● BROADCAST TAPE:</code>
    <code>AURAPDF PRO v2.3.2</code> &bull;
    <code>KEYSTONE WORKSTATION DEPLOYMENT v3.1.6</code> &bull;
    <code>NEW: STASHNODE</code> &bull;
    <code>NEW: NEXTLOOM</code> &bull;
    <code>IN-PAGE PDF CANVAS ENGINE</code> &bull;
    <code>WIN32 REGISTRY HOOKS</code> &bull;
    <code>SANDWICH OCR</code> &bull;
    <code>LINUX INOTIFY DAEMON</code> &bull;
    <code>REVERSE-ENGINEERED CDN EXTRACTION</code> &bull;
    <code>C++17 COORDINATE ALGORITHMS</code>
    <!-- BROADCAST_TAPE:END -->
  </sub>
</div>

---

<a id="00-dispatch"></a>
### `00 · DISPATCH` &mdash; Software Architecture & Systems

> *"Stop relying on bloated web wrappers. Start building high-performance, native systems that actually work."*

I am **Furkan Gültekin**, a **Software Developer & Desktop Architect** specializing in low-latency native desktop applications, background system daemon services, reverse-engineered network pipelines, and automated workstation deployments.

* **Engineering Philosophy:** Clean decoupled abstractions, mechanical verification gates, zero-telemetry offline privacy, and native execution over electron/webview bloat.
* **Flagship Maintainer:**
  * **[AuraPDF Pro](https://github.com/furkanndev/AuraPDF)** &mdash; Adobe Acrobat-grade Windows PDF workstation with on-canvas direct text editing, PyMuPDF engine, digital stylus signatures, AcroForms, and format conversion pipelines.
  * **[Keystone](https://github.com/furkanndev/KeyStone)** &mdash; Post-installation Windows deployment suite with 140+ Winget silent package installer, Win32 registry optimizer, and workstation migration manifests.
* **Academic Foundation:** B.S. in Information Systems Engineering.
* **Direct Transmission:** **[furkanndev.github.io](https://furkanndev.github.io)**

---

<a id="01-currently"></a>
### `01 · CURRENTLY` &mdash; What's Happening Now

<!-- CURRENTLY:START -->
| Signal | Focus Area | What's Shipped & Active |
| :---: | :--- | :--- |
| `[LIVE]` | **[AuraPDF Pro v2.3.2](https://github.com/furkanndev/AuraPDF)** | Standalone installer (`.exe`) deployed via Inno Setup 6; verified on-canvas direct text mutation, coordinate-aligned sandwich OCR, and AcroForm fill/serialization pipelines. |
| `[STABLE]` | **[Keystone Suite v3.1.6](https://github.com/furkanndev/KeyStone)** | Finalized curated 140+ software package database, real-time registry state validator (`HKCU`/`HKLM`), and automated workstation migration manifests. |
| `[ACTIVE]` | **[Social-Saver](https://github.com/furkanndev/Social-Saver)** | Zero-receipt CDN stream interceptor (`seen = false`) with automated webview session token persistence and in-memory streaming `.zip` exporter. |
| `[DAEMON]` | **[DirectoryChangeMonitor](https://github.com/furkanndev/DirectoryChangeMonitorService)** | Supervised Linux systemd background daemon auditing filesystem mutations with zero polling overhead via kernel `inotifywait`. |
| `[NEW]` | **[StashNode](https://github.com/furkanndev/StashNode)** | A lightweight media downloader that runs in Docker on a home server. Using iOS Shortcuts, it downloads content in the background from Instagram (Reels, posts/ca… (Python) |
| `[NEW]` | **[NextLoom](https://github.com/furkanndev/NextLoom)** | A web panel for managing and monitoring a home Linux server from the browser or from a Windows desktop app. It is not tied to a single server: it installs on an… (Python) |
<!-- CURRENTLY:END -->

---

<a id="02-flagships"></a>
### `02 · FLAGSHIPS` &mdash; Production Desktop Workstations

#### 01 / AuraPDF Pro &mdash; `High-Performance Desktop PDF Workstation`

> *"Acrobat-grade precision without telemetry, subscriptions, or bloat."*

Adobe Acrobat-grade desktop PDF workstation built for speed, offline privacy, and intensive document workflows. Built solo &mdash; from direct in-page text stream modification to low-latency PyMuPDF C++ rendering to the standalone Inno Setup 6 packaging pipeline.

* **Direct On-Canvas Editing:** Select, mutate, re-font, resize, and reflow text blocks directly on PDF pages in real time without external conversion.
* **Sandwich OCR Engine:** Coordinate-aligned searchable text layer generated beneath bitmap scans without visual degradation.
* **Document Conversion Pipelines:** Automated export to Microsoft Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`), and reflowable `.epub`.
* **Security & Form Serialization:** Stylus signatures, official PNG stamps, bidirectional AcroForms, Bates numbering, and permanent black-out redaction.
* **Production Packaging:** Standalone single-click installer (`.exe`) compiled via Inno Setup 6 with complete embedded runtime dependencies.

`Python 3.10+` &bull; `PyQt6 Native` &bull; `PyMuPDF C++ Engine` &bull; `ONNX / RapidOCR` &bull; `Inno Setup 6` &bull; `Win64`  
&rarr; **[View AuraPDF Pro Repository](https://github.com/furkanndev/AuraPDF)**

---

#### 02 / Keystone &mdash; `Automated Windows Deployment & Optimization Platform`

> *"Zero-friction workstation onboarding for fresh Windows 10 & 11 environments."*

Unified post-installation Windows workstation setup suite, package deployment engine, and registry optimization platform. Automates hours of manual configuration into a single declarative operation.

* **140+ Silent Deployments:** Automated silent package retrieval across essential developer toolchains, runtimes, and utilities via Winget integration.
* **Validated Registry Tweaks:** Reclaims taskbar end-task, legacy context menus, and debloats telemetry with real-time `[Active]/[Disabled]` inspection and 1-click rollback.
* **Pre/Post-Format Migration:** Exports browser bookmarks, Wi-Fi passwords, SSH keys, `.gitconfig`, PowerShell profiles, and VS Code configurations into executable deployment manifests.
* **Multi-Profile Isolation:** Independent workspace configurations (`Developer Setup`, `Gaming Rig`, `Clean Workstation`) with portable persistence.

`Python 3.11+` &bull; `PyQt6` &bull; `Win32 API` &bull; `Winget Integration` &bull; `Windows Registry` &bull; `PyInstaller` &bull; `Win64`  
&rarr; **[View Keystone Repository](https://github.com/furkanndev/KeyStone)**

---

<a id="03-works"></a>
### `03 · WORKS` &mdash; Things I've Built (<!-- WORKS_COUNT:START -->All 12 Repositories<!-- WORKS_COUNT:END -->)

<!-- WORKS_TABLE:START -->
| Index | Repository & Domain | Core Stack | Key Capabilities & Architecture |
| :---: | :--- | :--- | :--- |
| `01` | **[AuraPDF Pro](https://github.com/furkanndev/AuraPDF)**<br><code>FLAGSHIP</code> | `Python 3.10+`<br>`PyQt6` `PyMuPDF`<br>`Inno Setup 6` | Direct in-page text editing, sandwich OCR, AcroForms, Word/Excel export, standalone `.exe`. |
| `02` | **[Keystone](https://github.com/furkanndev/KeyStone)**<br><code>FLAGSHIP</code> | `Python 3.11+`<br>`PyQt6` `Win32`<br>`Winget` `PyInstaller` | 140+ silent package deployment, live registry optimization rollback, backup & migration manifests. |
| `03` | **[Social-Saver](https://github.com/furkanndev/Social-Saver)**<br><code>SYSTEMS</code> | `Python` `Flask 3.x`<br>`Reverse Eng` `Webview` | 100% anonymous CDN extraction (`seen = false`), automated session token capture, bulk `.zip` export. |
| `04` | **[DirectoryChangeMonitor](https://github.com/furkanndev/DirectoryChangeMonitorService)**<br><code>DAEMON</code> | `Bash 4+` `Systemd`<br>`Linux inotify` | Zero-polling kernel event loops via `inotifywait`, atomic audit logging across 6 POSIX event masks. |
| `05` | **[NavalStrike](https://github.com/furkanndev/NavalStrike)**<br><code>ARCADE</code> | `C#` `.NET`<br>`WinForms` `OOP` | Decoupled domain engine (`Savas.Library`) and presentation UI, interface contracts, 60 FPS loop. |
| `06` | **[HiddenObjectsGame](https://github.com/furkanndev/HiddenObjectsGame)**<br><code>TACTICAL</code> | `C#` `.NET`<br>`Procedural` `ANSI` | Dynamic 20x20 Cartesian grid, algorithmic collision-free object seeding, color-coded fog of war. |
| `07` | **[MatrixManipulator](https://github.com/furkanndev/MatrixManipulator)**<br><code>ALGORITHMS</code> | `Modern C++17`<br>`STL` `Algorithms` | Randomized 5x5 square matrix generation, in-place coordinate swaps ($A_{ij} \longleftrightarrow B_{ij}$), dot products ($O(n^3)$). |
| `08` | **[DealerDistribution](https://github.com/furkanndev/DealerDistribution)**<br><code>SIMULATION</code> | `C++` `Pointers`<br>`File I/O` `Streams` | Memory address pointer tracking with structured file serialization (`orders.txt`), randomized dealer traversal. |
| `09` | **[BusPassengerAllocation](https://github.com/furkanndev/BusPassengerAllocation)**<br><code>STRUCTURES</code> | `C` `GCC`<br>`Stack & List` | Sequential row-by-row seating allocation across dynamic multi-bus quotas (up to 8 buses), manifests. |
| `10` | **[IEEE754-Converter](https://github.com/furkanndev/IEEE754-Converter)**<br><code>LOW-LEVEL</code> | `C` `Bitwise`<br>`Computer Systems` | Single (32-bit float) and double (64-bit double) precision IEEE 754 bitwise extraction & synthesis. |
| `11` | **[StashNode](https://github.com/furkanndev/StashNode)**<br><code>PROJECT</code> | `Python`<br><code>GitHub</code> | A lightweight media downloader that runs in Docker on a home server. Using iOS Shortcuts, it downloads content in the background from Instagram (Reels, posts/ca… |
| `12` | **[NextLoom](https://github.com/furkanndev/NextLoom)**<br><code>PROJECT</code> | `Python`<br><code>GitHub</code> | A web panel for managing and monitoring a home Linux server from the browser or from a Windows desktop app. It is not tied to a single server: it installs on an… |
| `13` | **[Enclave](https://github.com/furkanndev/Enclave)**<br><code>PROJECT</code> | `Python`<br><code>GitHub</code> | Enclave is a zero-knowledge encrypted vault, steganographic media carrier, and integrated password manager. It protects sensitive files, credentials, and digita… |
<!-- WORKS_TABLE:END -->

---

<a id="04-stack"></a>
### `04 · STACK` &mdash; Technical Compendium

<table>
  <tr>
    <td width="24%"><code>01 / LANGUAGES</code></td>
    <td>
      <code>Python 3.11</code> &bull;
      <code>C# (.NET)</code> &bull;
      <code>Modern C++17</code> &bull;
      <code>C (GCC)</code> &bull;
      <code>Bash</code> &bull;
      <code>TypeScript</code> &bull;
      <code>JavaScript</code> &bull;
      <code>HTML5</code> &bull;
      <code>CSS3</code>
    </td>
  </tr>
  <tr>
    <td width="24%"><code>02 / GUI &amp; DESKTOP</code></td>
    <td>
      <code>Qt6</code> &bull;
      <code>PyQt6 / PySide6</code> &bull;
      <code>Windows Forms</code> &bull;
      <code>.NET Framework</code> &bull;
      <code>Flask 3.x</code> &bull;
      <code>FastAPI</code>
    </td>
  </tr>
  <tr>
    <td width="24%"><code>03 / SYSTEMS &amp; WIN32</code></td>
    <td>
      <code>Win32 API</code> &bull;
      <code>Windows Registry</code> &bull;
      <code>Winget CLI</code> &bull;
      <code>Linux Systemd</code> &bull;
      <code>Kernel inotify</code> &bull;
      <code>PyMuPDF Engine</code> &bull;
      <code>ONNX / RapidOCR</code>
    </td>
  </tr>
  <tr>
    <td width="24%"><code>04 / TOOLING &amp; DEVOPS</code></td>
    <td>
      <code>Git</code> &bull;
      <code>GitHub Actions</code> &bull;
      <code>Inno Setup 6</code> &bull;
      <code>PyInstaller</code> &bull;
      <code>Docker</code> &bull;
      <code>Visual Studio</code>
    </td>
  </tr>
  <tr>
    <td width="24%"><code>05 / DATA ARCHITECTURE</code></td>
    <td>
      <code>SQLite</code> &bull;
      <code>PostgreSQL</code> &bull;
      <code>Microsoft SQL Server</code> &bull;
      <code>Redis</code> &bull;
      <code>In-Memory Streams</code>
    </td>
  </tr>
</table>

---

<a id="05-telemetry"></a>
### `05 · TELEMETRY` &mdash; Analytics & Radar

<div align="center">
  <sub>
    <!-- TELEMETRY_STATS:START -->
    <code>12 REPOSITORIES</code> &bull;
    <code>2 PRODUCTION FLAGSHIPS</code> &bull;
    <code>5 CORE LANGUAGES</code> &bull;
    <code>100% OFFLINE PRIVACY</code>
    <!-- TELEMETRY_STATS:END -->
  </sub>
</div>

<br/>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=furkanndev&show_icons=true&bg_color=08080a&title_color=ebd79b&text_color=ede8df&icon_color=c9a24a&border_color=c9a24a&hide_border=false&include_all_commits=true&count_private=true" alt="Furkan's GitHub Stats" width="49%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=furkanndev&layout=compact&bg_color=08080a&title_color=ebd79b&text_color=ede8df&border_color=c9a24a&hide_border=false" alt="Top Languages" width="45%" />
</div>

<div align="center" style="margin-top: 15px;">
  <img src="https://streak-stats.demolab.com/?user=furkanndev&theme=dark&background=08080a&stroke=c9a24a&ring=c9a24a&fire=c9a24a&currStreakNum=ebd79b&sideNums=ede8df&currStreakLabel=c9a24a&sideLabels=c9a24a&border=c9a24a" alt="Streak Stats" width="49%" />
</div>

---

### `05b · RADAR` &mdash; Activity Pipeline

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/furkanndev/furkanndev/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/furkanndev/furkanndev/output/github-contribution-grid-snake.svg">
    <img alt="GitHub Contribution Snake Animation" src="https://raw.githubusercontent.com/furkanndev/furkanndev/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

---

<a id="06-contact"></a>
### `06 · CONTACT` &mdash; Dispatch & Communications

> *"Open for high-impact systems software, native desktop engineering, and architecture collaboration."*

<table>
  <tr>
    <td width="20%"><code>PORTFOLIO</code></td>
    <td><a href="https://furkanndev.github.io"><b>furkanndev.github.io</b></a> &mdash; <i>Live interactive portfolio & architecture station</i></td>
    <td align="right"><code>visit &nearr;</code></td>
  </tr>
</table>

---

<div align="center">
  <sub><code>CH 01 · BROADCAST END</code> &bull; <b>Furkan Gültekin</b> &bull; Desktop Architecture &amp; Systems Engineering</sub>
</div>
