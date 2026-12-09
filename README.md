# Hi, I'm Akshay Kumar 👋

![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&duration=3000&pause=800&color=3BA55D&center=true&vCenter=true&width=750&lines=Backend+%26+Systems+%7C+CS+Undergrad+at+IIIT+Lucknow;LeetCode+Knight+%7C+Codeforces+Specialist+%7C+CodeChef+4-Star;Node.js+%7C+Redis+%7C+MySQL+%7C+MongoDB+%7C+Python)

---

## 🚀 About Me

🎓 B.Tech **Computer Science and Business** at **IIIT Lucknow** (CGPA 8.06), graduating **June 2027**

💻 Interested in **backend systems, distributed systems and AI tooling**

⚙️ I like building things around **concurrency, caching, idempotency, databases and MCP-based agent tooling**

🏆 **LeetCode Knight (1872)** · **Codeforces Specialist (1518)** · **CodeChef 4-Star (1831)** · 1400+ problems solved

🧠 Top 3,000 nationwide, **Amazon ML Summer School 2025**

---

## 💻 Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Backend & Web

![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

### Databases & Infrastructure

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

# 🚀 Featured Projects

## 🥕 Carrot on Cloud

**Codeforces rating prediction platform: Express.js backend plus a Manifest V3 Chrome extension.**

- Deployed on **AWS EC2** with Docker Compose and Caddy HTTPS
- **Redis distributed lock** (`SET NX PX` with owner-validated Lua release) prevents duplicate computation across concurrent contest refreshes
- Serves **stale cached results while refreshing in the background**, so requests never wait on recalculation
- **FFT-based rating prediction** (adapted from open-source implementations) using convolution instead of pairwise comparisons
- **1,000-record batch upserts** into MySQL, with an on-demand computation fallback if the database connection fails

**Tech:** Node.js · Express.js · Redis · MySQL · Docker · Caddy · Chrome Extension

[GitHub](https://github.com/algoAkshay/Carrot-on-Cloud)

---

## 🧬 Helix

**Local-first shared memory layer for AI coding agents (beta).**

- Any MCP-compatible agent reads and writes the same project decisions and preferences through **12 MCP tools**, a CLI, and generated config for **8 clients**
- Write pipeline **redacts secrets** and classifies each fact as add, update, duplicate or replacement; replaced facts get a `valid_to` timestamp so history stays queryable
- **Hybrid search in a single SQLite file:** cosine vector search + FTS5 keyword search merged with Reciprocal Rank Fusion, graph expansion and multi-signal ranking, packed into a token budget
- **Quarantine** for facts from untrusted contributors, and **encrypted, signed export** that rejects tampered files
- **380 automated tests** (pytest)

**Tech:** Python · SQLite (FTS5) · MCP · PyNaCl

[GitHub](https://github.com/algoAkshay/helix) · [Website](https://helix-site.algoakshay.workers.dev/)

---

## 🍽️ IIITL Mess Portal

**Full-stack mess coupon and meal management app for my campus.**

- Google sign-in, online meal-coupon purchase, **QR check-in** and Gemini-assisted meal selection
- **Idempotent payment fulfilment:** signature-verified Razorpay webhooks and atomic order claims, so retries and replayed payments credit coupons only once
- **Double redemption prevented** with a single atomic MongoDB update; scanning restricted to authorized accounts
- Weekly coupon rollover with database cursors and batched writes; admin meal counts via MongoDB aggregation
- Deployed on Render with MongoDB Atlas

**Tech:** React · Node.js · Express.js · MongoDB · Razorpay · Google OAuth · Gemini

[GitHub](https://github.com/algoAkshay/IIITL-Mess-Portal)

---

# 🧪 Other Projects

- ⚡ **[Order Execution Client](https://github.com/algoAkshay/order-execution-client):** C++17 client for the Deribit API with JSON-RPC over WebSocket, TLS verification, RAII-managed WebSocket threads, CMake + Docker
- 🧠 **[RecallForge](https://github.com/algoAkshay/RecallForge):** research assistant that routes between persisted memory (MiniLM, FAISS, SQLite) and fresh web retrieval; 15/16 correct routing decisions on a held-out evaluation
- 🎮 **Deton8:** multiplayer Chain Reaction game with server-side game state (Node.js, TypeScript, Socket.IO, Docker)

---

# 🏆 Competitive Programming

- 🟢 **LeetCode:** Knight, **1872**
- 🔵 **Codeforces:** Specialist, **1518**
- 🟤 **CodeChef:** 4-Star, **1831**
- 🥇 CodeChef Starters 178 / 179: Global Rank **108 / 261**

---

# 📫 Connect with Me

<p align="left">

<a href="https://github.com/algoAkshay">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/akshay-k-65429b282">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="mailto:algoakshay07@gmail.com">
<img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</p>
