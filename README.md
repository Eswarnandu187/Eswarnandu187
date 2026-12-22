![Eswar Nandu - Machine Learning Engineer | IIT Tirupati](https://raw.githubusercontent.com/Eswarnandu187/Eswarnandu187/main/terrain.svg)

I'm **Surimilli Venkatasai Eswar Nandu**, an M.Tech student in Data Science and Artificial Intelligence at **IIT Tirupati**. I build systems that turn drone footage into 3D maps, give language models selective memory, and help coding agents learn from past attempts.

[LinkedIn](https://www.linkedin.com/in/surimilli/) &nbsp; / &nbsp; [OAgentFY](https://github.com/Eswarnandu187/OAgentFY) &nbsp; / &nbsp; [Repositories](https://github.com/Eswarnandu187?tab=repositories)

## What I'm building

### [OAgentFY](https://github.com/Eswarnandu187/OAgentFY) &nbsp; / &nbsp; Coding agents with memory

Six agents share the work of turning a request into tested code. My favorite problem here is deciding **what an agent should remember**. If a test fails and later passes, the supervisor needs the latest result while the next developer may still want to know what fixed it.

The framework tracks task dependencies, runs independent work in parallel, and combines keyword search, vector retrieval, and a code graph. It supports NVIDIA NIM and Ollama.

### [GeoStreamFusion](https://github.com/Eswarnandu187/3D_reconstruction) &nbsp; / &nbsp; Drone video to 3D meshes

For my M.Tech project, I'm training a frame selector to decide when to keep, swap, or skip a video frame. I also built checks for camera drift and gaps in coverage. On one difficult capture, the recovery step raised camera coverage from **60.8% to 98.9%**.

[Project walkthrough](https://eswarnandu187.github.io/3D_reconstruction/) &nbsp; / &nbsp; [Research poster (PDF)](https://eswarnandu187.github.io/3D_reconstruction/assets/poster.pdf)

### Selective memory for language models

I'm experimenting with a **19.85M-parameter recurrent model** in PyTorch. Two short-term buffers collect candidate memories before a learned gate decides what belongs in a persistent cache. I track when the model writes to memory and whether it uses those entries later.

## Beyond the prototypes

- **Quantrium Tech** &nbsp; / &nbsp; Software Engineer, 2023-2025. I built document classification and OCR pipelines, then worked on deploying them with Python, FastAPI, and Docker.
- **Innovation Excellence Award** &nbsp; / &nbsp; My GeoSpatial Intelligence Platform turns geospatial imagery into building and road features for GeoJSON export using SegFormer and ONNX Runtime.
- **GATE Data Science and AI** &nbsp; / &nbsp; All India Rank **230** in 2025 and **282** in 2024.

## Tools I use

| Area | Toolkit |
| :--- | :--- |
| Vision and 3D | PyTorch, OpenCV, COLMAP, DINOv2, SegFormer |
| Language and agents | Transformers, spaCy, MCP, Ollama, NVIDIA NIM |
| Deployment | ONNX Runtime, FastAPI, Docker, Redis, Kafka |
| Programming | Python, C++, SQL, Linux, Git |

Working on 3D reconstruction, long-context memory, or agent evaluation? [Let's compare notes on LinkedIn.](https://www.linkedin.com/in/surimilli/)
