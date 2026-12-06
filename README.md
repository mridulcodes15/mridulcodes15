<h1 align="center">Hi 👋, I'm Mridul Paradkar</h1>

<h3 align="center">
AI/ML Engineer in the making • Full-Stack Builder • First-Author Published Researcher
</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&center=true&vCenter=true&width=650&lines=Building+AI+products+real+people+use;Voice-first+apps+in+Kannada%2C+Hindi+%26+English;LLM+agents+%2B+ML+risk+models;Distributed+LLM+inference+on+Ray;Ship+it.+Test+it.+Fix+what+users+find." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mridul-paradkar-90260b3b5">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
  <a href="mailto:mridulparadkar.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://irjiet.com/common_src/article_file/IRJIET1040221776228130.pdf">
    <img src="https://img.shields.io/badge/Paper-IRJIET_2026-4B8BBE?style=for-the-badge&logo=readthedocs&logoColor=white" />
  </a>
</p>

---

## 👨‍💻 About Me

- 🎓 Third-year **B.E. Computer Science (AI & ML)** student at SIGCE, Navi Mumbai (University of Mumbai, graduating 2028)
- 🛠️ I build full-stack AI apps end to end: React/TypeScript frontends, FastAPI/Flask backends, LLM agents and ML models, tested and deployed
- 🔬 **LLM Research Intern** at SIGCE's AI & ML Research Division, where I scaled CPU-only LLM inference to 12 nodes on Ray (8.1 → 99.8 tokens/sec)
- 📄 **First-author paper** on facial-recognition attendance, published in IRJIET (Vol. 10, Issue 4, April 2026)
- 🏆 **AgentShield** was shortlisted for the Demo Round of the **Razorpay AI Buildathon 2026**
- 🌱 Currently sharpening DSA and building AI products that work for people outside the English-speaking internet

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,react,vite,tailwind,html,css,fastapi,flask,sqlite,mysql,docker,linux,git,github,vscode,pytorch,sklearn,opencv&perline=10" />
</p>

**Languages:** Python · TypeScript · SQL · C

**Backend & Web:** FastAPI · Flask · React 19 · Tailwind CSS · REST APIs · SQLAlchemy · Web Speech API · Streamlit

**AI & ML:** PyTorch · scikit-learn · OpenCV · Hugging Face Transformers · Ray · LLM APIs (Groq, Anthropic) · IBM watsonx Orchestrate

**Testing & DevOps:** pytest · Vitest · Locust · Docker · Render · Linux · Git/GitHub

<p align="center">

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-102230?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-FF6F00?style=flat-square)
![AI Agents](https://img.shields.io/badge/AI%20Agents-8A2BE2?style=flat-square)
![Distributed Systems](https://img.shields.io/badge/Distributed%20Systems-028CF0?style=flat-square&logo=ray&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![IBM watsonx](https://img.shields.io/badge/IBM%20watsonx-052FAD?style=flat-square&logo=ibm&logoColor=white)

</p>

---

# 🚀 Featured Projects

## 🗣️ Kelasa Mitra — Voice-First Job & Skill-Gap Guide for Bengaluru Workers

> Workers speak or type **one sentence in Kannada, Hindi or English** and get ranked nearby jobs with pay, distance and reasons, plus the skills that would unlock more jobs. Built solo for **IBM Bobathon: Build for Bengaluru 2026**.

**Tech:** React 19 • TypeScript • Tailwind CSS • FastAPI • SQLite (SQLAlchemy) • IBM watsonx Orchestrate • Docker • Render

### Highlights

* Voice or text input in 3 languages, mapped to 41 skills
* Skill-gap suggestions: up to 3 skills that unlock the most nearby jobs
* **97% skill recall** (42 of 45 top-3 results) on a 15-input benchmark, **17.8 ms** median processing time
* IBM watsonx Orchestrate agent behind a server-side proxy with timeout, fallback and rate limiting; every pay and distance figure comes from data, not the model
* Privacy-first: no accounts, nothing stored server-side
* **1,000+ automated tests** (pytest + Vitest)
* Tested with real workers (a security guard, two waste collectors, a domestic worker); fixed the bugs they found

<p>
  <a href="https://kelasa-mitra.onrender.com/">
    <img src="https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" />
  </a>
  <a href="https://github.com/mridulcodes15/Kelasa-mitra">
    <img src="https://img.shields.io/badge/View_Project-GitHub-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

## 🛡️ AgentShield — Risk & Authorization Layer for AI-Agent Payments

> When an AI agent tries to pay, AgentShield decides **ALLOW / STEP_UP / BLOCK** using an LLM that reads your spending rules in plain language and an ML model that scores the risk.

**Tech:** Python • scikit-learn • Groq API • Razorpay Test API • SQLite • Streamlit

### Highlights

* Natural-language spending rules parsed by an LLM (Groq)
* Logistic Regression risk model using spending deviation, transaction velocity and merchant familiarity
* **97.8% precision** and **100% protective-intervention recall** on a held-out benchmark
* Payments gated through Razorpay Test Mode, with persistent transaction history

🏆 **Shortlisted for the Demo Round — Razorpay AI Buildathon 2026**

<p>
  <a href="https://agentshield-ai.streamlit.app">
    <img src="https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  </a>
  <a href="https://github.com/mridulcodes15/AgentShield">
    <img src="https://img.shields.io/badge/View_Project-GitHub-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

## 🧠 Smart Attendance System Using Facial Recognition

> A web app that marks attendance with real-time face recognition. Published as a first-author paper.

**Tech:** Python • Flask • OpenCV • SQLite

### Highlights

* **97.8% face detection** and **95.4% recognition accuracy** across 30 students
* Role-based dashboards for admin, faculty and students
* Timetable-aware subject mapping and anti-spoofing
* Excel export, monthly tracking and alerts for attendance below 75%

<p>
  <a href="https://github.com/mridulcodes15/smart-attendance-system-using-facial-recognition">
    <img src="https://img.shields.io/badge/View_Project-GitHub-black?style=for-the-badge&logo=github" />
  </a>
  <a href="https://irjiet.com/common_src/article_file/IRJIET1040221776228130.pdf">
    <img src="https://img.shields.io/badge/Read_Paper-IRJIET-4B8BBE?style=for-the-badge&logo=readthedocs&logoColor=white" />
  </a>
</p>

---

# 🔬 Experience

## LLM Research Intern

### AI & ML Research Division — Smt. Indira Gandhi College of Engineering

**June 2026 – July 2026**

Distributed CPU-only LLM inference across ordinary lab workstations.

* Scaled a Ray-based inference service from **2 to 12 TinyLlama worker nodes**, with round-robin routing and a prompt-splitting parallel mode
* Raised throughput from **8.1 to 99.8 tokens/sec** (1 → 10 nodes) with a custom benchmarking harness and Locust load tests
* Traced a parallel-efficiency drop (53.7% → 5.9%) to uneven generation lengths across sub-tasks
* Debugged 6 cluster failures across 12 machines, including an autoscaler deadlock and subnet routing issues
* Compared GPT-2, Phi-2, Qwen 0.5B and TinyLlama on output quality, latency and RAM
* **Vice Group Leader & Lead Documentation** for a 7-member team

---

# 📄 Publications

**Smart Attendance System Using Facial Recognition** — First Author
IRJIET, Vol. 10, Issue 4, pp. 153–159, April 2026 · [Read the paper](https://irjiet.com/common_src/article_file/IRJIET1040221776228130.pdf)

---

# 🌟 Leadership & Community

### 🎪 College Ambassador — Techfest, IIT Bombay

Outreach and student engagement for **Techfest 2026–27**.

### 🌌 Student Coordinator — Ad Astra, AI & ML Department Club, SIGCE

Event coordination, documentation and department activities.

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=mridulcodes15&theme=tokyonight&hide_border=true" />
</p>

---

## 🌱 What I'm Exploring

```text
AI Agents & tool-using LLMs
Speech & multilingual AI for Indian languages
Efficient / on-device LLM inference
Computer Vision
DSA with Python
```

---

<p align="center">
  <b>Building AI that works for everyone, one project at a time. 🚀</b>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=mridulcodes15&label=Profile%20Views&color=blueviolet&style=flat" />
</p>
