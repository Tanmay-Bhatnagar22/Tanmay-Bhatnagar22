<div align="center">

<h1>Tanmay Bhatnagar</h1>

<p><strong>Cybersecurity &amp; Digital Forensics &nbsp;|&nbsp; Security-Focused Software Development</strong></p>

<a href="https://github.com/Tanmay-Bhatnagar22">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1200&color=10B981&center=true&vCenter=true&width=640&lines=Cybersecurity+%26+Digital+Forensics;Building+Practical+Security+%26+DFIR+Tools;Metadata+Forensics+%26+Host+Integrity+Monitoring;Applied+Cryptography+%26+Data+Protection;Secure+Full-Stack+Software+Development" alt="Animated introduction: Cybersecurity & Digital Forensics, Building Practical Security & DFIR Tools, Metadata Forensics & Host Integrity Monitoring, Applied Cryptography & Data Protection, Secure Full-Stack Software Development" />
</a>

<p>B.Tech Computer Science and Engineering student building practical digital forensics, host security, cryptographic, and full-stack software.</p>

<p>
  <a href="https://www.linkedin.com/in/tanmay-bhatnagar-vit">LinkedIn</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/Tanmay-Bhatnagar22">GitHub</a> &nbsp;&bull;&nbsp;
  <a href="mailto:tanmaybhatnagar760@gmail.com">Email</a> &nbsp;&bull;&nbsp;
  <a href="https://leetcode.com/u/Tanmay-Bhatnagar/">LeetCode</a>
</p>

</div>

---

## About Me

I am a B.Tech Computer Science and Engineering student specializing in **Cybersecurity and Digital Forensics**. My focus is on designing and building practical security software—spanning metadata forensics, host-based file integrity monitoring, authenticated file encryption, and security-conscious full-stack applications.

I approach software development with an emphasis on clear architecture, automated testing, defensive coding, and transparent documentation of trust boundaries and limitations. I am continuously expanding my skills in security research, digital forensics, and systems programming through hands-on engineering.

---

## Featured Cybersecurity Projects

My core security projects address three complementary stages of defensive cybersecurity: **Investigation** ([TraceLens](https://github.com/Tanmay-Bhatnagar22/TraceLens)), **Detection** ([Nexis](https://github.com/Tanmay-Bhatnagar22/Nexis)), and **Protection** ([Aesora](https://github.com/Tanmay-Bhatnagar22/Aesora)).

### 1. [TraceLens](https://github.com/Tanmay-Bhatnagar22/TraceLens) *(Investigation)*

**Local Metadata Forensics, Privacy Risk Assessment & Sanitization Toolkit**

Digital files frequently embed hidden metadata—such as GPS coordinates, author identities, internal network paths, and revision histories—that can expose sensitive personal or organizational details. TraceLens addresses this by providing a local, deterministic desktop and CLI toolkit for inspecting, scoring, editing, and reporting file metadata without external network calls.

- **Key Capabilities:** Multi-format extraction across documents, images, audio/video, archives, SQLite databases, and binaries; YAML-driven privacy risk scoring (`0–100`) and heuristic timeline/anomaly checks; field-level editing and `.bak`-backed sanitization; local SQLite history (`file_metadata.db`); and PDF, JSON, CSV, Excel, and TXT reporting.
- **Architecture & Stack:** Python 3.10+, Tkinter GUI, `argparse` + `Rich` CLI, dependency-injected `ServiceContainer`, `PyPDF2`, `Pillow`, `piexif`, `mutagen`, `python-docx`, `hachoir`, `ReportLab`, `Matplotlib`, and `SQLite`.
- **Engineering & Security:** 225 passing `pytest` tests, Windows GUI and CLI installers (`v2.0.0`), 100% offline processing, and documented format-specific sanitization boundaries.
- **Links:** [Repository](https://github.com/Tanmay-Bhatnagar22/TraceLens) &nbsp;|&nbsp; [Releases (v2.0.0)](https://github.com/Tanmay-Bhatnagar22/TraceLens/releases) &nbsp;|&nbsp; [Documentation](https://github.com/Tanmay-Bhatnagar22/TraceLens/blob/main/docs/README.md)

---

### 2. [Nexis](https://github.com/Tanmay-Bhatnagar22/Nexis) *(Detection)*

**File Integrity Monitoring & Host-Based Tamper Detection CLI**

Unauthorized filesystem modifications often go undetected when systems rely on one-off manual hashing utilities. Nexis bridges the gap between ad-hoc hash checks and heavy enterprise agents by maintaining structured SHA-256 baselines, classifying filesystem drift, and monitoring directories in real time.

- **Key Capabilities:** Streaming SHA-256 digest calculation (8 KB buffer); schema-versioned JSON baseline creation; recursive integrity scans classifying `UNCHANGED`, `MODIFIED`, `NEW`, and `DELETED` files; real-time directory monitoring via Java NIO `WatchService`; and severity-classified alerting (`nexis.log`, `events.json`) with filterable investigation reports.
- **Architecture & Stack:** Java 26+, Apache Maven (Shade fat JAR), `picocli`, `Gson`, `JUnit Jupiter` 5, and Inno Setup (Windows installer).
- **Engineering & Security:** `LinkOption.NOFOLLOW_LINKS` symlink traversal protection during scans, 7-bit US-ASCII CLI output, 186 JUnit 5 tests across 20 test classes, and an explicit STRIDE threat model documenting local baseline trust boundaries.
- **Links:** [Repository](https://github.com/Tanmay-Bhatnagar22/Nexis) &nbsp;|&nbsp; [Architecture](https://github.com/Tanmay-Bhatnagar22/Nexis/blob/main/docs/ARCHITECTURE.md) &nbsp;|&nbsp; [Security Design](https://github.com/Tanmay-Bhatnagar22/Nexis/blob/main/docs/SECURITY_DESIGN.md)

---

### 3. [Aesora](https://github.com/Tanmay-Bhatnagar22/Aesora) *(Protection)*

**C++17 Authenticated File Encryption & Decryption Utility**

Files stored on untrusted media or transferred across systems require both confidentiality and tamper detection. Aesora is a cross-platform interactive CLI utility that protects arbitrary binary files at rest using authenticated encryption and password-based key derivation backed by OpenSSL `libcrypto`.

- **Key Capabilities:** AES-256-GCM authenticated encryption (`EVP_aes_256_gcm`), PBKDF2-HMAC-SHA256 key derivation (`310,000` iterations via `PKCS5_PBKDF2_HMAC`), per-file 128-bit random salt and 96-bit IV via `RAND_bytes()`, and 128-bit GCM tag verification in a compact 52-byte-overhead `.aesora` binary format.
- **Architecture & Stack:** C++17, OpenSSL (`libcrypto` EVP), CMake 3.12+, CTest, and Inno Setup.
- **Engineering & Security:** Echo-suppressed password input (Win32 `SetConsoleMode` / Unix `termios`), `volatile` memory zeroing of key and plaintext buffers, unified authentication failure errors, CTest suite (8 test functions, 13 assertions), and transparent documentation of un-audited status and memory/endianness caveats.
- **Links:** [Repository](https://github.com/Tanmay-Bhatnagar22/Aesora) &nbsp;|&nbsp; [Cryptography Design](https://github.com/Tanmay-Bhatnagar22/Aesora/blob/main/docs/CRYPTOGRAPHY.md) &nbsp;|&nbsp; [Threat Model](https://github.com/Tanmay-Bhatnagar22/Aesora/blob/main/docs/THREAT_MODEL.md)

---

## Research & Software Engineering Projects

### [Explainable-Autism-Detection](https://github.com/Tanmay-Bhatnagar22/Explainable-Autism-Detection)

**Academic Research Full-Stack Web Application (v0.1.0 MVP)**

An academic research web application demonstrating an explainable multimodal deep learning workflow across two independent analysis branches—facial emotion classification and behavioural movement analysis—built with privacy-first engineering and explicit explainability boundaries.

- **Implemented Functionality:** Single-page React interface with interactive Recharts probability, ablation, and illustrative 16-frame temporal attention visualizations; typed FastAPI REST API (`/api/health`, `/api/models/status`, `/api/demo/*`, `/api/metrics`); fail-closed capability checks; and bounded local media validation (`Pillow`, `OpenCV`).
- **Security & DevOps:** Multi-stage non-root Docker build with SHA256-pinned base images, ASGI upload-blocking and body-limit middleware (`403 UPLOADS_DISABLED` in hosted mode), bounded LRU rate limiting, CSP and security headers, and automated test coverage (126 `pytest` + 7 `node --test` tests).
- **Simulated Mode Disclosure:** The `v0.1.0` deployment operates strictly in **mock-only mode** (`MODEL_MODE=mock`) using fixed simulated JSON fixtures and illustrative attention weights; Grad-CAM is explicitly marked unavailable. It is an academic research prototype and is **not** a clinically validated diagnostic or screening tool.
- **Links:** [Repository](https://github.com/Tanmay-Bhatnagar22/Explainable-Autism-Detection) &nbsp;|&nbsp; [Live Demo (Render)](https://explainable-autism-detection.onrender.com) &nbsp;|&nbsp; [API Specification](https://github.com/Tanmay-Bhatnagar22/Explainable-Autism-Detection/blob/main/docs/API_SPEC.md)

---

## Technical Skills

**Programming Languages**

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,cpp,c,java,js" alt="Programming languages: Python, C++, C, Java, JavaScript" />
  </a>
</p>

**Web & Backend Development**

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=react,fastapi,tailwind,vite,html,css" alt="Web and backend technologies: React, FastAPI, Tailwind CSS, Vite, HTML, CSS" />
  </a>
</p>

**Databases**

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=sqlite,mysql" alt="Databases: SQLite, MySQL" />
  </a>
</p>

**DevOps, Build & Platforms**

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=git,github,docker,linux,cmake,maven" alt="DevOps, build tools, and platforms: Git, GitHub, Docker, Linux, CMake, Maven" />
  </a>
</p>

**Cybersecurity, Digital Forensics & Cryptography**

- **Forensics & Host Security:** File metadata extraction & sanitization, heuristic privacy risk scoring, File Integrity Monitoring (FIM), host-based tamper detection, symlink-safe filesystem traversal
- **Applied Cryptography:** AES-256-GCM authenticated encryption, PBKDF2-HMAC-SHA256 key derivation, SHA-256 streaming digests, OpenSSL (`libcrypto` EVP)
- **Application & Container Security:** STRIDE threat modeling, ASGI security middleware, CSP & security headers, bounded rate limiting, non-root multi-stage Docker hardening

---

## Research Interests & Current Learning

While my projects demonstrate hands-on engineering in metadata forensics, host integrity monitoring, and applied cryptography, I am actively studying and exploring the following areas to deepen my domain expertise:

- **Digital Forensics & Incident Response (DFIR):** Evidence preservation workflows, artifact correlation, and timeline reconstruction
- **Malware & Vulnerability Analysis:** Host-level persistence mechanisms, static/dynamic inspection concepts, and threat intelligence
- **Applied Cryptography & Memory Safety:** Secure key/memory lifecycle management, authenticated file formats, and cryptographic testing
- **Secure Software Engineering:** Threat modeling, automated security testing, and reproducible DevSecOps pipelines

---

## GitHub Statistics

<p align="center">
  <img src="./github-stats.svg" alt="Tanmay Bhatnagar's GitHub statistics summary" height="165" />
  <img src="./top-languages.svg" alt="Tanmay Bhatnagar's most-used programming languages on GitHub" height="165" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Tanmay-Bhatnagar22&theme=tokyonight&hide_border=true" alt="Tanmay Bhatnagar's GitHub contribution streak statistics" height="165" />
</p>

---

## Professional Links

- **LinkedIn:** [linkedin.com/in/tanmay-bhatnagar-vit](https://www.linkedin.com/in/tanmay-bhatnagar-vit)
- **GitHub:** [github.com/Tanmay-Bhatnagar22](https://github.com/Tanmay-Bhatnagar22)
- **Email:** [tanmaybhatnagar760@gmail.com](mailto:tanmaybhatnagar760@gmail.com)
- **LeetCode:** [leetcode.com/u/Tanmay-Bhatnagar](https://leetcode.com/u/Tanmay-Bhatnagar/)
- **Portfolio Website:** *Currently in development*
