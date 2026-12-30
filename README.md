# Graph CV 🚀 | AI-Powered Resume Roaster, ATS Evaluator & Open-Source Matcher

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Valkey](https://img.shields.io/badge/Valkey-3C6E9F?style=for-the-badge&logo=valkey&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)

**Graph CV** is a high-performance, event-driven AI career engineering platform built for precise ATS evaluation, brutal resume roasting, dual-mode bullet enhancement, live LaTeX editing, and skill-matched open-source discovery. Built to achieve **100% layout retention** of both resumes and Job Descriptions (JDs), it utilizes image-based multimodal processing to bypass traditional, error-prone text parsers.

By decoupling heavy LLM workloads from the main application thread using **BullMQ** backed by **Valkey**, orchestrating multi-agent workflows with **LangGraph** and the **Adaption AI Engine**, and streaming live job states via **Valkey Pub/Sub + Server-Sent Events (SSE)**, Graph CV delivers a seamless, real-time, non-blocking user experience with 99.9% task reliability.

---

## 🌐 Live Links

- **Frontend Application:** [https://graph-cv-frontend.vercel.app](https://graph-cv-frontend.vercel.app)
- **Backend API:** [https://graphcv-api.onrender.com](https://graphcv-api.onrender.com)
- **Swagger API Documentation:** [https://graphcv-api.onrender.com/api-docs](https://graphcv-api.onrender.com/api-docs)

---

## ✨ Core Features

- **Multimodal Data Extraction:** Bypasses standard PDF parsers by uploading documents to Cloudinary as images, using multimodal models via the **Adaption AI Engine** for pixel-perfect layout and context retention.
- **ATS Evaluator:** Compares extracted resume data against targeted Job Descriptions (JDs) to generate precise compatibility scores, matched/missing skill matrices, and actionable gap analyses.
- **Dual-Mode Resume Enhancer:** Processes and rewrites weak resume bullets in parallel using **LangGraph**—supporting both **Normal Mode** (impact & verb upgrades) and **JD-Tailored Mode** (aligned directly to a target job description).
- **Resume Roaster:** Deep-dives into document flaws, aggressively flagging cliché fluff, vague bullet points, missing quantifiable metrics, and filler skills—paired with concrete, recruiter-ready fixes.
- **Skill-Matched Open-Source Matcher:** Automatically converts your extracted resume skills (e.g., `TypeScript`, `Python`, `Go`) into a curated feed of active, unassigned public GitHub issues filtered by repository activity and star thresholds, complete with daily unlock quotas and skill-based filtering.
- **Real-Time Job Streaming (Valkey Pub/Sub + SSE):** Eliminates wasteful client polling by broadcasting live worker progress and completion events from background workers through **Valkey Pub/Sub** directly to the browser over persistent **Server-Sent Events (SSE)** connections.
- **Client-Side LaTeX Studio:** Empowers users to make immediate formatting and content adjustments using an integrated **Monaco Editor** with live PDF preview—shifting compilation overhead to the client for instant feedback.

---

## 🏗️ System Architecture & Workflow

Graph CV is built on a scalable, event-driven asynchronous architecture powered by the **Adaption AI Engine**, **LangGraph**, **MongoDB**, **BullMQ**, **Valkey** (Queue, Cache & Pub/Sub), and **Server-Sent Events (SSE)**. Heavy AI inference and matching tasks are processed off the main thread to prevent timeouts and gracefully manage API rate limits.

### Main System & Data Flow

This diagram illustrates the end-to-end data flow and job lifecycle of Graph CV, from user upload to real-time result delivery:

<p align="center">
  <img src="assets/graphcv-architecture.png" alt="Graph CV Main System Architecture & Data Flow" width="100%" />
</p>

1. **Image Uploads (via Cloudinary APIs):** Users upload resume and JD images, which are securely hosted on Cloudinary.
2. **Job Creation & SSE Subscription:** Job metadata (`JOB ID`, Cloudinary URLs, context) is persisted in MongoDB. The `JOB ID` is immediately returned to the client, which opens a lightweight **Server-Sent Events (SSE)** stream to listen for real-time updates.
3. **Asynchronous Processing (BullMQ & Valkey):** Jobs are enqueued in **Valkey** via **BullMQ** and picked up by a dedicated worker pool, decoupling heavy AI workloads from the Express API response cycle.
4. **LangGraph & Adaption AI Orchestration:** Workers pass extracted data into a multi-agent **LangGraph** pipeline powered by the **Adaption AI Engine** (`glm-5.2`, `qwen3.5-397b`, `qwen-SEA-LION-v5-397b-a17b-plus`, `deepseek-v4.1-flash-1017`, `gemini-3.8-flash`, and `gemini-3.5-flash-lite`). Specialized agents (Roaster, ATS Evaluator, Parallel Text Enhancers) process tasks concurrently before a **Final Judge Agent** aggregates and validates the output.
5. **Real-Time Delivery (Valkey Pub/Sub → SSE):** As workers transition through stages and persist final results to MongoDB, they publish state events to **Valkey Pub/Sub** channels. The API server subscribes to these channels and pushes instant updates over **SSE** directly to the client UI and Monaco LaTeX Editor.
6. **Open-Source Matching Pipeline:** Extracted resume skills are queried against live GitHub APIs with Valkey-backed caching and daily rate/quota tracking to surface fresh, unassigned issues tailored to the user's stack.

---

### 🚀 Deep Dive: Text Enhancer Sub-Pipeline

Graph CV goes beyond simple rephrasing; it utilizes a multi-agent pipeline powered by the **Adaption AI Engine** to quantify impact, optimize action verbs, and align with technical domain skills.

<p align="center">
  <img src="assets/text-enhancer-sub-pipeline.png" alt="Graph CV Internal Document Enhancer Logic" width="100%" />
</p>

#### **The Enhancer Workflow:**

The raw, extracted text block is passed to the **Multi-Agent Orchestrator (Adaption AI Engine)**, which coordinates three specialized agents operating in parallel:

1. **Agent 1: Experience Text Enhancer:** Quantifies business and technical impact, injects strong action verbs, and converts passive responsibilities into measurable ownership metrics.
2. **Agent 2: Projects Text Enhancer:** Clarifies technical system architecture, highlights core tech stack and throughput, and structures scope, complexity, and outcomes.
3. **Agent 3: Achievements & Skills Enhancer:** Standardizes metric formats, elevates awards and leadership, and aligns skills directly with targeted job domains via RAG context injection.

All agent outputs are synthesized and critiqued by the **Final Judge Agent** to ensure consistency, accuracy, and grammar before being streamed back to the client.

---

## 🛠️ Tech Stack

- **Frontend:** React.js, Tailwind CSS v4, Framer Motion, Monaco Editor
- **Backend:** Node.js, Express.js, Server-Sent Events (SSE)
- **Database:** MongoDB, Mongoose
- **Asset Storage:** Cloudinary
- **Queue, Caching & Pub/Sub:** Valkey, BullMQ
- **AI / LLM Orchestration:** Adaption AI Engine (`glm-5.2`, `qwen3.5-397b`, `qwen-SEA-LION-v5-397b-a17b-plus`, `deepseek-v4.1-flash-1017`, `gemini-3.8-flash`, `gemini-3.5-flash-lite`), LangGraph
- **Open-Source Discovery:** GitHub REST/GraphQL API
- **Infrastructure:** Docker (for containerized services & background workers)

---

## 🔮 Future Roadmap (Coming Soon)

We are constantly iterating to make Graph CV the ultimate career engineering tool. Planned additions include:

- **Robust CI/CD Pipelines:** Implementing GitHub Actions for automated linting, testing, and zero-downtime deployments.
- **Job Board Browser Extension:** A 1-click Chrome/Edge extension to grab Job Descriptions directly from LinkedIn, Indeed, or YC Work at a Startup and pipe them straight into the ATS Evaluator.
- **Advanced User Analytics Dashboard:** Track ATS compatibility scores over time, visualize keyword gaps, and monitor overall readiness based on industry trends.
- **Direct Cloud Integrations:** Seamlessly import existing resumes from Google Drive, Notion, or sync directly with LinkedIn profile data.
- **A/B Resume Testing:** Generate and manage multiple variations of your resume targeted at different roles (e.g., Frontend vs. Full-Stack) and track which yields the highest ATS match rate.

---

## 🚀 Getting Started

Follow these instructions to set up and run the system on your local machine.

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [Valkey](https://valkey.io/) (Running locally or via Docker)
- [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas)
- Adaption AI Engine API Key
- Cloudinary Account
- GitHub Personal Access Token (for Open-Source Matcher)

### 1. Clone the Repository

```bash
git clone https://github.com/lucky-ali-786/graph-cv.git
cd graph-cv
```

### 2. Install Dependencies

Install the required packages for both the backend and frontend:

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 3. Environment Variables

Create a `.env` file in the `backend` directory and configure your API keys and ports:

```env
PORT=5000
MONGO_URI="your_mongodb_uri"
VALKEY_URL="redis://127.0.0.1:6379"
ADAPTION_API_KEY="your_adaption_ai_api_key"
CLOUDINARY_CLOUD_NAME="your_cloud_name"
CLOUDINARY_API_KEY="your_cloudinary_key"
CLOUDINARY_API_SECRET="your_cloudinary_secret"
GITHUB_TOKEN="your_github_token"
```

### 4. Run the Development Servers

Because of the decoupled architecture, run the backend API server, the BullMQ background worker, and the frontend client simultaneously.

**Terminal 1: Start the Backend Server**
```bash
cd backend
npm run dev
```

**Terminal 2: Start the Background Worker**
```bash
cd backend
npm run worker
```

**Terminal 3: Start the React Frontend**
```bash
cd frontend
npm run dev
```
