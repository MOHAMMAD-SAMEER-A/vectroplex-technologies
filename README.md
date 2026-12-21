<div align="center">

<img src="assets/images/logo-emblem.png" alt="Vectroplex Technologies Emblem" width="88" />

# Vectroplex Technologies

**Autonomous Systems • Deterministic Financial Intelligence • Hyperlocal Commerce Mesh**

Official corporate web portal for **Vectroplex Technologies** (Tamil Nadu, India) — a zero-build static multi-page web application engineered around a **Crisp White Theme** enterprise design system.

[![HTML5](https://img.shields.io/badge/HTML5-Multi--Page%20Static-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](assets/js/)
[![Design System](https://img.shields.io/badge/Theme-Crisp%20White%20Enterprise-1D4ED8?style=flat-square)](assets/css/custom.css)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vectroplex%20Technologies-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/vectroplex-technologies/)

[Explore Portal](index.html) · [Tech Whitepaper](technology.html) · [Fleet Telemetry](status.html) · [Internship Cell](careers.html)

</div>

---

## Overview

Vectroplex Technologies builds cyber-physical hardware and intelligent software infrastructure across three strategic divisions:

| Division | Platform | Focus | Current Stage |
| :--- | :--- | :--- | :--- |
| **Div-01** | **VectroBank™ Autonomous Terminal** | Unstaffed micro-branch kiosks with dual-spectrum optical scanning, biometrics, FIPS 140-3 security enclaves, and 48h solar/LiFePO4 failover | Pilot Hardware Validated |
| **Div-02** | **TaxPulse™ Cognitive Engine** | Deterministic OCR & rule-based GST/ITC (Section 16(2)) invoice reconciliation and audit-ready compliance pipelines | Rules Engine Active |
| **Div-03** | **NearGrid™ Hyperlocal Mesh** | GeoHash Level 7 spatial inventory discovery and prepaid walk-in reservation mesh connecting consumers with local merchants | Spatial Mesh Tested |

This repository hosts the corporate web presence, interactive feasibility model, technical architecture whitepaper, simulated fleet telemetry dashboard, and student internship cell.

---

## Pages & Features

### 1. Corporate Portal (`index.html`)
- **Live Network Ticker**: Persistent top status bar displaying simulated edge fleet status, OCR latency, uptime, and quick command trigger.
- **Hero & Core Pillars**: Cyber-physical autonomy, deterministic compliance, and hyperlocal commerce mesh highlights.
- **Company Profile & Leadership**: Vision, mission, and leadership cards (*The Vectors Behind the System*) for Karthikeya Manikandan S (Founder), Mohammad Sameer A (Co-Founder), and Johnjoshwa R (CTO).
- **Interactive Deployment Scenarios (`#scenarios`)**: Tabbed case-study explorer powered by `assets/js/scenarios.js` covering Rural/Semi-Urban Banking, MSME Tax & ITC Reconciliation, and Hyperlocal Retail Preservation.
- **Strategic Technology Portfolio (`#portfolio`)**: Overview of the VectroBank™, TaxPulse™, and NearGrid™ platforms with implementation targets and roadmap status.
- **Institutional Pilot Feasibility & Unit Economics Model (`#economics`)**: Interactive 3-column TCO simulator (`assets/js/calculator.js`) comparing traditional staffed branches against autonomous terminal fleets:
  - Preset cluster scenarios (`3-Node Pilot`, `10-Node District Cluster`, `25-Node Regional Network`).
  - Dynamic sliders for terminal count (`1–50`) and monthly traditional branch OpEx (`₹80,000–₹2,50,000`).
  - Live Indian currency formatting (`₹`, `Lakhs`, `Cr`), 3-year capital preserved, cost reduction %, payback horizon, monthly OpEx savings, and investor-lens platform ARR yield.
  - One-click CTA that pre-fills the contact form with the selected node count.
- **Product & R&D Roadmap (`#roadmap`)**: 3-phase timeline spanning active validation (Phase 1), standalone product portals (Phase 2, Q3–Q4 2026), and fleet expansion (Phase 3, 2027).
- **Student Internship Banner & Industry Validation**: Highlights the collaborative talent cell and partner feedback.
- **Corporate Inquiry Form (`#contact`)**: Direct phone, WhatsApp Business, copy-to-clipboard corporate email, LinkedIn link, and interactive EmailJS-backed contact form with setup-mode WhatsApp fallback and error handling.
- **Global Command Center (`Cmd+K` / `Ctrl+K`)**: Keyboard-driven quick-jump dialog (`assets/js/command-palette.js`) for sections, pages, LinkedIn, and audio FX toggling.

### 2. Technical Whitepaper (`technology.html`)
- **Unified Tri-System Architecture** breakdown: Cyber-Physical Edge Nodes, Cognitive Compliance Relay, and Hyperlocal Mesh Network.
- **Autonomous Terminal Hardware Specification Matrix**: Subsystem specs covering Broadcom BCM2711, Microchip ATECC608B + Infineon OPTIGA™ TPM 2.0, Sony IMX477 dual-spectrum optics, hardened 3mm cold-rolled steel micro-vault, and triple-input AC/Solar/LiFePO4 power.
- **Security & Regulatory Alignment**: Zero-trust mTLS 1.3 (Ed25519), RBI cybersecurity framework alignment, GSTN GSP/ASP protocols, and ISO/IEC 27001:2022 standards.

### 3. Fleet Telemetry & Status (`status.html`)
- Global health banner and auto-refreshing simulated telemetry metrics (`99.98%` uptime, `48` active nodes, OCR latency, mesh throughput).
- Regional node cluster table (`TN-CBE-01`, `TN-CHE-04`, `KA-BLR-02`, `TS-HYD-03`) with interactive **Test Ping** diagnostics.
- Live-scrolling operational log console and enterprise SLA summary.

> **Note:** All telemetry figures, node statuses, log entries, and ping durations on `status.html` are client-side simulations generated by `assets/js/telemetry.js`.

### 4. Student Collaborative Internship Cell (`careers.html`)
- Program value pillars and 4 specialization tracks: **Edge Hardware & IoT**, **Computer Vision & AI**, **Full-Stack Web & Systems**, and **Hyperlocal Growth & Ops**.
- Interactive **Applicant Skill Test** diagnostic question with synthesized audio feedback.
- Fast-track application form that formats applicant details and opens the founder WhatsApp communication channel.

---

## Architecture

```mermaid
flowchart TD
    subgraph Pages["Static HTML Pages"]
        I["index.html<br/>(Corporate Portal)"]
        T["technology.html<br/>(Tech Whitepaper)"]
        S["status.html<br/>(Fleet Telemetry)"]
        C["careers.html<br/>(Internship Cell)"]
    end

    subgraph Styles["Design System"]
        CSS["assets/css/custom.css<br/>(Crisp White Tokens)"]
        TW["Tailwind CSS (CDN)"]
    end

    subgraph JS["Client-Side Modules (assets/js/)"]
        SFX["sound-fx.js<br/>(Web Audio FX)"]
        CMD["command-palette.js<br/>(Cmd+K Dialog)"]
        SCEN["scenarios.js<br/>(Scenario Tabs)"]
        CALC["calculator.js<br/>(TCO & ROI Model)"]
        TEL["telemetry.js<br/>(Simulated Fleet Feed)"]
        SIM["simulators.js<br/>(Standalone Module)"]
    end

    subgraph External["External Services & CDNs"]
        GTag["Google Tag<br/>(GTM-MLRDTNK5)"]
        EJS["EmailJS SDK v4<br/>(service_5svzorw)"]
        Icons["Lucide Icons & Google Fonts"]
    end

    Pages --> Styles
    Pages --> External
    I --> SFX & CMD & SCEN & CALC
    T --> SFX & CMD
    S --> SFX & CMD & TEL
    C --> SFX & CMD
    I --> EJS
```

---

## Repository Structure

```text
vectroplex-technologies/
├── index.html                        # Main corporate portal & unit economics simulator
├── technology.html                   # Technical architecture whitepaper & hardware specs
├── status.html                       # Simulated live fleet telemetry & node diagnostics
├── careers.html                      # Student collaborative internship cell & quiz
├── AGENTS.md                         # Repo rules (auto-push workflow & Crisp White Theme)
├── .gitignore                        # OS, log, and IDE ignores
├── README.md                         # Project documentation
└── assets/
    ├── css/
    │   └── custom.css                # Crisp White Theme tokens, glass nav, sliders & animations
    ├── js/
    │   ├── calculator.js             # Institutional Pilot Feasibility & 3-Yr TCO model
    │   ├── command-palette.js        # Global Cmd+K / Ctrl+K navigation shortcuts
    │   ├── scenarios.js              # Interactive deployment scenario switcher
    │   ├── simulators.js             # Standalone terminal, tax & radar simulator library*
    │   ├── sound-fx.js               # Zero-dependency Web Audio API UI synthesizer
    │   └── telemetry.js              # Simulated real-time fleet telemetry & ping tester
    └── images/
        ├── favicon.png               # Site favicon
        ├── apple-touch-icon.png      # iOS home screen icon
        ├── logo-emblem.png           # Primary brand emblem
        ├── logo-emblem-clean.png     # Alternate clean emblem variant
        ├── logo-full-dark.png        # Full dark logo asset
        ├── logo-original.jpg         # Original source logo
        ├── test-clean-dark.png       # Visual QA asset
        ├── test-emblem-on-dark.png   # Visual QA asset
        └── team/                     # Leadership portraits (.jpg served, .png sources)
            ├── karthikeya.{jpg,png}
            ├── mohammad-sameer.{jpg,png}
            └── johnjoshwa.{jpg,png}
```

<sub>* `assets/js/simulators.js` defines `window.terminalSim`, `window.taxSim`, and `window.radarSim` prototypes and is not currently linked by any HTML page.</sub>

---

## Local Development

This project has **no package manager, bundler, or build step**. Any static HTTP server will serve it directly.

```bash
# Clone the repository
git clone https://github.com/MOHAMMAD-SAMEER-A/vectroplex-technologies.git
cd vectroplex-technologies

# Option 1: Python 3 built-in server
python3 -m http.server 8000

# Option 2: Node.js static server
npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## External Integrations & Configuration

| Service | Usage | Status / Notes |
| :--- | :--- | :--- |
| **Tailwind CSS (Play CDN)** | Utility styling across all pages | Inline `tailwind.config` sets fonts (`Plus Jakarta Sans`, `Space Grotesk`, `JetBrains Mono`) and `brand.*` colors |
| **Lucide Icons** | UI iconography | Loaded via `https://unpkg.com/lucide@latest` (brand LinkedIn icons use inline official SVG paths) |
| **Google Tag (`GTM-MLRDTNK5`)** | Analytics tag | Embedded in `<head>` of all 4 HTML pages |
| **EmailJS Browser SDK v4** | Contact form delivery (`index.html`) | `serviceId: "service_5svzorw"` is linked; `publicKey` and `templateId` remain placeholders (`YOUR_PUBLIC_KEY`, `YOUR_TEMPLATE_ID`) |

### Completing EmailJS Setup

In [`index.html`](index.html), locate `EMAILJS_CONFIG` near the bottom of the file and replace the two remaining placeholders:

```javascript
const EMAILJS_CONFIG = {
  publicKey: "YOUR_PUBLIC_KEY",      // EmailJS Account > API Keys
  serviceId: "service_5svzorw",      // Already configured Gmail service
  templateId: "YOUR_TEMPLATE_ID",    // EmailJS Email Templates
  targetEmail: "vectroplextechnologies@gmail.com"
};
```

While placeholders are present, submitting `#contactForm` runs gracefully in **setup mode** and opens a pre-filled WhatsApp fallback link.

Template variables dispatched by the form:
`from_name`, `organization`, `phone_number`, `reply_to`, `from_email`, `area_of_interest`, `message`, `to_email`, `timestamp`.

### Audio FX Persistence
- Procedural Web Audio feedback (`assets/js/sound-fx.js`) is muted by default and toggled via the navbar speaker button or `Cmd+K` command palette.
- State is persisted in `localStorage` under the key `vectro_audio_enabled`.

---

## Design System Guidelines

Per [`AGENTS.md`](AGENTS.md), all UI additions and updates must adhere to the **Crisp White Theme**:
- **Primary background**: `#ffffff` (`bg-white`)
- **Subtle surfaces**: `#f8fafc` (`bg-slate-50`)
- **Borders**: `#e2e8f0` (`border-slate-200`)
- **Typography**: high-contrast slate (`text-slate-950`, `text-slate-800`, `text-slate-600`)
- **Accents**: blue (`#1d4ed8`), emerald (`#059669`), cyan (`#0284c7`), indigo, and amber badges/states
- Avoid full-section or card dark backgrounds unless explicitly requested.

---

## Deployment

The site is ready for zero-config static hosting (e.g., **Render Static Site**, **GitHub Pages**, **Netlify**, or **Vercel**):
- **Build Command**: *(none / leave blank)*
- **Publish Directory**: `.` (repository root)
- Pushing to `main` triggers continuous deployment on connected hosting providers (per `AGENTS.md`).

---

## Known Notes

- The `<dialog id="cmd-palette-dialog">` markup is currently defined only in `index.html`, so while `command-palette.js` is loaded on `technology.html`, `status.html`, and `careers.html`, the `Cmd+K` modal currently opens on `index.html`.
- Leadership portrait `<img>` tags in `index.html` serve the compressed `.jpg` files; uncompressed `.png` variants remain stored in `assets/images/team/`.
- On `index.html`, the EmailJS form requires `publicKey` and `templateId` to send live emails directly to the corporate inbox.

---

## Contact

- **Official Inquiries**: [vectroplextechnologies@gmail.com](mailto:vectroplextechnologies@gmail.com)
- **LinkedIn**: [Vectroplex Technologies](https://www.linkedin.com/company/vectroplex-technologies/)
- **Repository**: [MOHAMMAD-SAMEER-A/vectroplex-technologies](https://github.com/MOHAMMAD-SAMEER-A/vectroplex-technologies)

---

<div align="center">
  <sub>© 2026 Vectroplex Technologies. All rights reserved.</sub>
</div>
