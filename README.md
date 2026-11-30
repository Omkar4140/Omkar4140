<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Omkar%20Lokhande&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=AI%20%2F%20ML%20Engineer&descSize=20&descAlignY=60" width="100%" alt="header" />

<a href="https://portfolio-omkar-lokhande.up.railway.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=640&lines=Real-time+Voice+AI+agents;Hybrid+RAG+pipelines+%7C+FAISS+%2B+BM25;Multi-agent+systems+with+CrewAI;Computer+Vision+with+YOLOv8" alt="Typing SVG" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio-omkar-lokhande.up.railway.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/omkar-l/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:omkar.lokhande4140@gmail.com)
![Open to work](https://img.shields.io/badge/Open_to_work-22C55E?style=for-the-badge)

</div>

---

## 👨‍💻 About

I build **production AI systems**: real-time voice agents, retrieval pipelines and multi-agent automation, taken from research to deployment on AWS.
M.Sc. in Artificial Intelligence (CGPA **9.27 / 10**), B. K. Birla College, Mumbai. Based in Mumbai, India.

- 🎙️ Shipped a multilingual **Voice AI assistant** (LiveKit + Sarvam + GPT-4o-mini) to 2 client deployments
- 🔎 Built **hybrid RAG**: FAISS + BM25, Reciprocal Rank Fusion, MMR, ONNX cross-encoder reranking
- 🤖 Designed **15+ n8n workflows** across 6+ clients (Salesforce, LinkedIn, Google Workspace)
- 🚦 Real-time **computer vision** with YOLOv8, OpenCV and OCR

---

## ⚡ Impact

| Metric | Result | How |
|---|---|---|
| Voice response latency | **~3.5 s → ~1.0 s** (≈70% faster) | ONNX translation (800 ms → 150 ms), pre-computed embedding caches, speculative caching on STT interim transcripts |
| Voice AI deployments | **2 clients** | LiveKit WebRTC on AWS EC2 via Docker Compose |
| Automation | **15+ workflows, 6+ clients** | n8n + Salesforce, LinkedIn, Google Workspace |
| Retrieval quality | Hybrid search + rerank | FAISS + BM25 → RRF → MMR → ONNX cross-encoder |

---

## 🧠 Voice AI pipeline

```mermaid
flowchart LR
    A[User audio<br/>LiveKit WebRTC] --> B[Silero VAD]
    B --> C[Sarvam STT]
    C --> D[ONNX translation]
    C -. interim transcripts .-> S[(Speculative cache)]
    D --> E[Hybrid retrieval<br/>FAISS + BM25 + RRF]
    S -.-> E
    E --> F[ONNX cross-encoder rerank]
    F --> G[GPT-4o-mini]
    G --> H[Sarvam TTS]
    H --> A
```

---

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,docker,aws,git,opencv,sklearn,pandas,numpy,postgres,linux" alt="skills" />
</p>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square)
![LiveKit](https://img.shields.io/badge/LiveKit-000000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=flat-square&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square)

---

## 🚀 Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**Research Agents (CrewAI)**](https://github.com/Omkar4140/research-agents-crewai) | 3-agent sequential pipeline (Researcher → Analyst → Writer) with Pydantic-validated outputs, deployed on Streamlit Cloud | CrewAI · Groq · Llama-3.3-70B · Streamlit |
| [**Traffic Violation Detection**](https://github.com/Omkar4140/traffic_violation_hugging_face_v3) | Real-time detection of helmet, red-light and speed violations plus licence-plate OCR through modular pipelines | YOLOv8 · EasyOCR · OpenCV · Gradio |
| [**RAG Chatbot**](https://github.com/Omkar4140/RAG_Chatbot) | Semantic Q&A over uploaded PDFs with retrieval-augmented generation | LangChain · FAISS · OpenAI / Groq |
| [**StoryForge**](https://github.com/Omkar4140/StoryForge) | Turns a topic into a narrated short video with synced captions and voiceover, fully automated | Groq · Whisper · edge-tts · MoviePy |

---

## 💼 Experience

**Junior AI Engineer — Axia Data Technologies LLP** *(Apr 2025 – Apr 2026)*
Voice AI, hybrid RAG, n8n automation, CrewAI multi-agent POCs, web-scraping pipelines (BrowserUse, Crawl4AI, Firecrawl) and a VAPI voice pre-screening assistant.

**Machine Learning Intern — Codsoft & CognoRise Infotech** *(Mar 2024 – May 2024)*
Spam and fraud detection (SMOTE, PR-AUC), genre classification, house-price prediction and cancer detection.

---

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Omkar4140&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Omkar4140&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

---

## 📫 Let's build something together

Open to AI/ML engineering roles, freelance projects and collaborations.

**[Portfolio](https://portfolio-omkar-lokhande.up.railway.app/)** · **[LinkedIn](https://www.linkedin.com/in/omkar-l/)** · **[omkar.lokhande4140@gmail.com](mailto:omkar.lokhande4140@gmail.com)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer" width="100%" alt="footer" />
