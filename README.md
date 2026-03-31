<div align="center">

<!-- Typing SVG Header -->
[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=28&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+Salam+Budiarto+%F0%9F%91%8B;Go+Backend+Engineer;AI+%26+Data+Engineer;Building+Systems+from+Scratch)](https://git.io/typing-svg)

<br/>

<!-- Profile Views & Followers -->
![Profile Views](https://komarev.com/ghpvc/?username=salambudiarto&color=00d9ff&style=flat-square&label=Profile+Views)
[![GitHub followers](https://img.shields.io/github/followers/salambudiarto?label=Followers&style=flat-square&color=00d9ff)](https://github.com/salambudiarto?tab=followers)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/salambudiarto)
[![Website](https://img.shields.io/badge/Website-sba.web.id-00d9ff?style=flat-square&logo=google-chrome&logoColor=white)](https://sba.web.id)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/salambudiarto)

</div>

---

## 👨‍💻 About Me

I'm a **Backend & AI Engineer** based in Surabaya, Indonesia, with a strong focus on building high-performance, resource-efficient systems from first principles. I specialize in Go for backend and infrastructure work, complemented by Python for AI/ML and data engineering.

I enjoy diving deep into systems internals — from designing custom storage engines and binary wire protocols to building data pipelines and AI-powered applications. My philosophy: **understand the fundamentals, then build something lean and production-ready**.

```go
var salam = Engineer{
    Name:       "Salam Budiarto",
    Location:   "Surabaya, East Java 🇮🇩",
    Focus:      []string{"Go Backend", "AI Engineering", "Data Engineering"},
    CurrentWork: "Building efficient systems & AI-integrated services",
    Available:   true, // Open to projects & collaborations
}
```

---

## 🛠️ Tech Stack

### 🔵 Primary — Go Backend & Systems

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=for-the-badge&logo=google&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TCP/Binary Protocol](https://img.shields.io/badge/TCP%2FBinary_Protocol-FF6B35?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### 🟡 AI & Data Engineering

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LLM/AI](https://img.shields.io/badge/LLM%2FAI_Engineering-412991?style=for-the-badge&logo=openai&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

### ⚙️ Infrastructure & Tooling

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

---

## 🚀 Highlight Project

### 🗄️ [BSEngine — Binary Storage Engine](https://github.com/salambudiarto/binary-storage-engine)

> A production-grade, embedded key-value storage engine written in Go — built entirely from scratch.

Inspired by the internals of **PostgreSQL** and **SQLite**, BSEngine implements a full database storage stack in under **1,700 lines of idiomatic Go**:

| Component | Implementation |
|-----------|----------------|
| 📄 **Page Layout** | Slotted-page (4 KiB), slot directory, linked chunk overflow |
| 💾 **Durability** | Write-Ahead Log (WAL) with CRC32 per entry + fsync |
| ♻️ **Crash Recovery** | Full WAL replay on startup — zero data loss after clean crash |
| 🧠 **Buffer Pool** | LRU cache (64 MB) with pin-count eviction |
| 💤 **Idle Management** | Shrinks pool to ~256 KB, reclaims heap to OS after inactivity |
| 🔌 **Wire Protocol** | Custom binary TCP protocol, persistent connections |
| 📊 **Observability** | Structured JSON logging, health opcode (`OpStats`) |
| 🏗️ **Defragmentation** | Shadow copy-on-write with atomic file swap |

**Designed for extreme constraints:** 128 MB RAM, 1 Core CPU — with sub-second warm restarts via index checkpointing.

```
⭐ 2 stars  •  Go 100%  •  MIT License
```

---

## 📊 GitHub Stats

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=salambudiarto&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=salambudiarto&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=salambudiarto&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

</div>

---

## 🏗️ What I'm Currently Working On

- 🔭 Building **AI-integrated backend services** using Go + LLM APIs
- 🌱 Deepening expertise in **distributed systems** and **data engineering pipelines**
- 🧪 Exploring **vector databases** and **RAG (Retrieval-Augmented Generation)** architectures
- 📦 Contributing to and expanding **BSEngine** — adding TTL, replication, and TLS support

---

## 💡 Engineering Principles

```
▸ Build lean — understand before abstracting
▸ Performance is a feature, not a luxury
▸ Observability first — structured logs, metrics, health checks
▸ Resource efficiency matters (especially on constrained environments)
▸ Write code that explains itself
```

---

## 🤝 Let's Connect & Collaborate

I'm open to:
- 💼 **Freelance / Contract** — Go backend, AI engineering, data pipelines
- 🤝 **Open Source Collaboration** — systems, storage, AI tooling
- 💬 **Technical Discussions** — databases, Go internals, AI architecture
- 🎯 **Full-time Opportunities** — remote-friendly roles

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salam_Budiarto-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/salambudiarto)
[![Website](https://img.shields.io/badge/Website-sba.web.id-00d9ff?style=for-the-badge&logo=google-chrome&logoColor=white)](https://sba.web.id)
[![Kaggle](https://img.shields.io/badge/Kaggle-salambudiarto-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/salambudiarto)
[![Instagram](https://img.shields.io/badge/Instagram-@salambudiarto-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/salambudiarto)

</div>

---

<div align="center">

*"The best systems are the ones that do exactly what they need to — nothing more, nothing less."*

⚡ **Based in Surabaya, Indonesia** · Available for remote work globally

</div>
