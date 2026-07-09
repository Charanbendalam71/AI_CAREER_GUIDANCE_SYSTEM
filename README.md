# 🚀 CareerOS: The Next-Gen AI Career Navigator

![CareerOS Banner](https://placehold.co/1000x300/0b0f19/ffffff.png?text=CareerOS+|+AI+and+Prolog)

> **Stop guessing your future. Let the Hybrid AI Engine calculate it.** 

Welcome to **CareerOS**! This isn't your grandfather's career counselor. This is a high-octane, hybrid intelligence system merging the raw logical deduction of **SWI-Prolog** with the creative generation and adaptability of **Google Gemini 2.5 Flash LLM**. 

Whether you're a Kotlin maverick aiming for AI development, or a seasoned DevOps techie looking to pivot, CareerOS synthesizes your raw skills, personality, and interests to carve out your ultimate professional destiny.

---

## ✨ Features That Set Us Apart

- 🧠 **Hybrid Inference Architecture:** Combines deterministic rule-based matching (Prolog KB) with LLM fallbacks (Gemini) for skills it has never seen before.
- 🎯 **Pinpoint Skill Gap Analysis:** Tells you exactly what you're missing for your dream role.
- 🛣️ **Dynamic Generation Roadmap:** Lays down step-by-step learning progression using AI.
- 🗣️ **NLP-Empowered Inputs:** Don't want to pick from a list? Just type about yourself. "I build APIs in Node and love playing with Docker on weekends" works flawlessly.
- ⚡ **Lightning Fast React UI:** A sleek, dark-themed, highly interactive user experience.

---

## 🛠️ The Technology Stack

### **Frontend**
- **React.js** (Vite)
- **Tailwind CSS** (for that buttery smooth, ultra-modern dark UI)

### **Backend**
- **Node.js** & **Express** (Robust API Gateway)
- **MongoDB** (Storing user profile insights securely)
- **SWI-Prolog** (The heart of our pure logic Knowledge Base)
- **Google Gemini API** (The brain of our NLP & fallback engine)

---

## 🚀 Getting Started (Zero to Hero)

### 1. Prerequisites
- **Node.js** (v18+)
- **MongoDB** (Running locally or via Atlas)
- **SWI-Prolog** (Must be installed and accessible in your environment path)

### 2. Clone & Setup
```bash
git clone https://github.com/Mohan-96a/Career_Guidance_System-Prolog.git
cd Career_Guidance_System-Prolog
```

### 3. Environment Variables
You do **NOT** need to ignore `.env.example`. This file serves as a blueprint! Just copy it to create your own local `.env`:

```bash
cd backend
cp .env.example .env
```
Inside `.env`, plug in your keys including:
- `MONGODB_URI`
- `JWT_SECRET`
- `GEMINI_API_KEY`
- `SWIPL_PATH` (Point this to your Prolog executable)

### 4. Ignite the Engines 🏎️💨

**Start the Backend:**
```bash
cd backend
npm install
npm start
```

**Start the Frontend:**
```bash
cd frontend
npm install
npm run dev
```

Your localized portal to professional enlightenment will be live at `http://localhost:5173`! 

---

## 🛡️ License

This project is open-source. Build the future, together!
