<div align="center">
  <img src="assets/banner.svg" alt="Soorykant Pratap Singh — Senior Software Engineer (C++17, VC++, Qt, Win32 API)" width="100%" />
</div>

<br/>

<div align="center">
  <a href="mailto:spsingh8477@gmail.com">
    <img src="https://img.shields.io/badge/spsingh8477%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email Soorykant Pratap Singh" />
  </a>
  <img src="https://img.shields.io/badge/4.3%2B_Years_Exp-0F172A?style=for-the-badge&logo=cplusplus&logoColor=34D399" alt="4.3+ Years Experience" />
  <img src="https://img.shields.io/badge/Gurugram%2C_India-0F172A?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM0RDM5OSI+PHBhdGggZD0iTTEyIDJDOC4xMyAyIDUgNS4xMyA1IDljMCA1LjI1IDcgMTMgNyAxM3M3LTcuNzUgNy0xM2MwLTMuODctMy4xMy03LTctN3ptMCA5LjVhMi41IDIuNSAwIDAgMSAwLTUgMi41IDIuNSAwIDAgMSAwIDV6Ii8+PC9zdmc+" alt="Gurugram, India" />
</div>

<br/>

> **Senior C++ / VC++ & Qt Software Engineer** with **4.3+ years** of production experience architecting high-performance **Windows** and **macOS** desktop applications. Specialized in **Modern C++ (11/14/17)**, **Win32 API / MFC / COM internals**, **multithreaded raw disk I/O**, **secure data sanitization (NIST 800-88, DoD 5220.22-M)**, and **legacy MFC-to-Qt UI modernization**.

---

## Core Engineering Pillars

<div align="center">
  <img src="assets/pillars.svg" alt="Core Engineering Pillars: Modern C++, Windows Internals, Cross-Platform Qt UI, Diagnostics and Cloud APIs" width="100%" />
</div>

---

## Engineering Impact & Architecture

- **Legacy MFC → Qt Modernization:** Re-architected legacy **VC++ / MFC** modules (`v6.0` release) into modular **Qt Widgets** UI components by decoupling business logic into pure C++ service layers and localizing across **7 languages** via **Qt Linguist** (`.ts`/`.qm`).
- **High-Throughput Multithreaded Disk I/O:** Engineered concurrent storage pipelines (`std::thread`, `QThread`, `Qt Concurrent`, mutex synchronization) with **OS write-buffer bypass** for direct raw storage access—maximizing erasure throughput while keeping desktop UI responsive.
- **Windows Internals & Shell Extensions:** Delivered volume wiping, full-drive sanitization, **Windows Task Scheduler** automation, **Active Directory (AD)** remote erasure workflows, and a native **COM Shell Extension DLL** (`IShellExtInit` / `IContextMenu`) for Explorer right-click quick-erase.
- **Security, Licensing & Cloud Pipelines:** Implemented **NIST 800-88** and **DoD 5220.22-M** compliant erasure with post-erasure verification, **OpenSSL / AES** encrypted license activation, and an asynchronous producer-consumer **OAuth 2.0 PKCE** cloud deletion engine with **HTTP 429/503** exponential backoff.
- **Production Diagnostics & End-to-End Ownership:** Diagnosed and resolved memory leaks, race conditions, and field crash dumps using **WinDbg (`.dmp`)**, **AddressSanitizer (ASan)**, and **CRT Debug Heap**, owning design/code reviews, auto-updaters, custom enterprise builds, and root-cause triage.

---

## Flagship Commercial Systems Shipped

| Product / Module | Platforms | Core Stack | Engineering Scope |
| :--- | :--- | :--- | :--- |
| **BitRaser File Erasure (v6.0)** | Windows, macOS | `C++17` `VC++` `Qt Widgets` `Qt Linguist` `OpenSSL` `libcurl` | Redesigned Qt Widgets UI, scheduled & remote AD erasure, 7-language localization, multithreaded NIST 800-88 / DoD 5220.22-M wiping & verification |
| **DriveCleanerEX (Japan Edition)** | Windows | `VC++` `Win32 API` `COM Shell Extension` `i18n / l10n` | Full-drive & volume sanitization, Explorer context-menu COM DLL (`IShellExtInit` / `IContextMenu`), localized bootable Japanese Windows environment |
| **Google Drive Eraser** | Windows, macOS | `C++` `Qt Network` `OAuth 2.0 (PKCE)` `REST API` `libcurl` | Loopback HTTP OAuth 2.0 PKCE flow, async producer-consumer deletion pipeline with exponential-backoff rate limiting (`HTTP 429/503`) |
| **Hardware Diagnostics** | macOS | `C++` `Qt` `macOS Diagnostics` | Native hardware diagnostics suite covering CPU, GPU, memory, battery, and internal subsystem testing |

---

## Technical Arsenal

| Domain | Technologies & Standards |
| :--- | :--- |
| **Languages** | `C++11` · `C++14` · `C++17` · `VC++ (Visual C++)` · `STL` · `SQL` |
| **Desktop & Windows Internals** | `Qt 5/6 (Widgets, Core, Network, Concurrent, SQL, Linguist)` · `MFC` · `Win32 API` · `COM` · `Shell Extensions` · `Task Scheduler` · `Remote Registry (AD)` |
| **Concurrency & Memory** | `std::thread` · `QThread` · `std::atomic` · `Mutex` · `RAII` · `Smart Pointers` · `Move Semantics` · `IPC` · `Design Patterns` |
| **Storage, Security & Cloud** | `Raw Disk I/O` · `NIST 800-88` · `DoD 5220.22-M` · `OpenSSL` · `AES` · `OAuth 2.0 (PKCE)` · `libcurl` · `REST APIs` · `JSON` · `i18n / l10n` |
| **Diagnostics & Tooling** | `Visual Studio (MSVC)` · `Qt Creator (qmake)` · `WinDbg (.dmp)` · `AddressSanitizer (ASan)` · `CRT Debug Heap` · `Git` · `MariaDB` · `MySQL` |

---

## Experience & Education

- **Senior Software Engineer** — **Stellar Information Technology Pvt. Ltd.** *(Sep 2022 – Present · Gurugram, India)*
  Engineering commercial cross-platform desktop data-sanitization and diagnostics products in Modern C++, VC++, MFC, Win32 API, COM, and Qt.
- **Web Developer Intern** — **Codules Technology Pvt. Ltd.** *(Jun 2021 – Aug 2021 · Greater Noida, India)*
  Built dynamic vehicle insurance web modules with Bootstrap, JavaScript, and MySQL; optimized relational schema & SQL policy search queries.
- **B.Tech in Computer Science & Engineering** — **IIMT College of Engineering, Greater Noida** *(2018 – 2022 · CGPA: 7.10 / 10.0)*

---

<div align="center">
  <sub>Built with clean Markdown &amp; custom repo-hosted SVGs · Always happy to connect on <a href="mailto:spsingh8477@gmail.com">spsingh8477@gmail.com</a></sub>
</div>
