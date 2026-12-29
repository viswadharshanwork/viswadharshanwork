<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Viswa Dharshan S — Intelligent Systems Builder. Engineering across hardware, intelligence, and code." src="./assets/header-dark.svg" width="100%" />
</picture>

<br />

### About Me

I'm a second-year **B.Tech Mechatronics, Robotics, and Automation Engineering** student at **VIT Chennai** (`2025–2029`), building at the intersection of hardware, applied artificial intelligence, and software engineering.

My work focuses on turning technical concepts into inspectable, demonstrable systems—combining satellite computer vision, deterministic AI agent controls, embedded microcontroller firmware, parametric CAD, and full-stack web applications. Alongside software projects, I have completed industrial automation training in **PLC, HMI, VFD, and SCADA** systems and academic coursework in **SolidWorks** mechanical design.

I'm currently open to **internships, undergraduate research collaborations, and technical engineering projects** where I can contribute, learn, and build carefully.

---

### Selected Engineering Projects

| Project | Focus & Verified Scope | Core Stack | Status | Links |
| :--- | :--- | :--- | :--- | :--- |
| **ForestGuard AI** | Multi-temporal Sentinel-2 forest monitoring with NDVI thresholding and an experimental PyTorch U-Net (`86.60% IoU` on a held-out crop from the same July 2021 Acre scene; not cross-region generalization). GitHub Actions runs offline `pytest` and frontend builds; browser contrast validation ran separately locally. | Python, PyTorch, FastAPI, React, TypeScript, Rasterio, Leaflet | Deployed Demo (`v1.2.0`, MIT) | [Repo](https://github.com/viswadharshanwork/ForestGuard-AI) · [Live Demo](https://forestguard-ai-rose.vercel.app/) |
| **DeskBuddy** | XIAO ESP32-S3 Sense desk companion with non-blocking shared-I2C firmware (OLED, SHT40, touch, button, piezo) and a parametric `60 mm` CadQuery enclosure (`20`-part fit-check assembly). Prior simulation ran on a DevKit in Tinkered; physical XIAO bench testing is pending. | C++, Arduino, PlatformIO, ESP32-S3, CadQuery | Preliminary Firmware & CAD | [Repo](https://github.com/viswadharshanwork/DeskBuddy) |
| **Odor Explorer** | Dockerized scientific web lab integrating **pretrained upstream OpenPOM** 10-model MPNN models (*Lee et al., Science 2023*) for 138-descriptor scent prediction, RDKit 2D rendering, and reverse search across `4,983` molecules. My contribution covers the FastAPI API, search pipeline, Next.js UI, and Docker setup. | FastAPI, Next.js, TypeScript, RDKit, Docker, OpenPOM | Local Docker App | [Repo](https://github.com/viswadharshanwork/odor-explorer) |
| **Sentinel AI** | Experimental LangGraph agent architecture separating deterministic tool-authorization rules, workspace path boundaries, risk tiers, secret redaction, SQLite audit logging, and human-in-the-loop approvals from LLM reasoning. Does not claim formal security guarantees. | Python, LangGraph, Gemini API, SQLite | Experimental Prototype | [Repo](https://github.com/viswadharshanwork/sentinel-ai) |
| **Online Fraud Detection** | Imbalanced tabular classification pipeline applying exact duplicate removal, a stratified `60/20/20` split, and a balanced `200`-tree Random Forest (`81.89% PR-AUC`, `71.58%` fraud recall; SMOTE explored separately, not in final model; uncalibrated probabilities). | Python, Scikit-Learn, Pandas, Streamlit | ML Prototype (Local UI) | [Repo](https://github.com/viswadharshanwork/online-fraud-detection-ml) |
| **EchoMark** | Browser-based classroom attendance app transmitting rotating codes over `ggwave` audible/ultrasound audio with live Web Audio waveform visualization, `20 s` grace window, and CSV export. Multi-room noisy classroom testing is planned. | React, TypeScript, Web Audio API, ggwave, Appwrite | Deployed Web App | [Repo](https://github.com/viswadharshanwork/EchoMark) · [Live Demo](https://echomark-six.vercel.app) |
| **Passage** | Grounded AI travel planner pairing five Next.js API routes, OpenStreetMap Overpass discovery, deterministic ranking, OSRM routing, MapLibre GL maps, and Zod-validated Gemini itineraries (`localStorage` persistence; no backend DB/auth). | Next.js, TypeScript, Zod, MapLibre GL, Gemini API | Local Prototype | [Repo](https://github.com/viswadharshanwork/passage-ai-travel-planner) |

> **Transparency Note:** `openlake` in my public repository list is an upstream fork of `openlake-project/openlake`, not original work. All projects above are student engineering builds and research prototypes—not peer-reviewed publications or production-certified systems.

---

### Technical Competencies

- **Applied AI & Machine Learning:** PyTorch, Scikit-Learn, U-Net Segmentation, Random Forest, Imbalanced Evaluation (`PR-AUC`, `IoU`, `Dice/F1`), LangGraph, Gemini API, RDKit, Pretrained OpenPOM Integration
- **Embedded Systems & IoT:** C++, Seeed XIAO ESP32-S3, Arduino / PlatformIO, Non-Blocking Firmware, Shared-I2C Sensors (`SHT40`, OLED), NPTEL IoT Certification
- **Software Engineering:** TypeScript, JavaScript, Python, SQL, React, Next.js, FastAPI, REST APIs, Zod, SQLite, Docker Compose, GitHub Actions CI, `pytest`
- **Mechatronics & Industrial Automation:** SolidWorks (Assemblies, 2D Drawings, Sheet Metal, BOMs), CadQuery, Allen-Bradley PLC, HMI, VFD, SCADA *(certified training — IPCS Global Madurai)*
- **Engineering Tools:** Git, GitHub, Vercel, Render, Rasterio, MapLibre GL, Streamlit

---

### Current Engineering Interests

- Multi-temporal remote-sensing segmentation, change detection, and cross-region generalization
- Deterministic safety policies and human-in-the-loop controls for tool-using AI agents
- Embedded sensing, firmware reliability, and cyber-physical mechatronic systems

---

### Connect With Me

- **Portfolio:** [viswa-dharshan.vercel.app](https://viswa-dharshan.vercel.app/)
- **LinkedIn:** [linkedin.com/in/viswa-dharshan-s](https://www.linkedin.com/in/viswa-dharshan-s)
- **Email:** [viswadharshanwork@gmail.com](mailto:viswadharshanwork@gmail.com)
