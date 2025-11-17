# IMAS – Intelligent Medical Agentic System

![IMAS Logo](https://img.shields.io/badge/IMAS-Medical%20AI-blue?style=for-the-badge)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

**AI-powered platform for intelligent medical assistance and symptom analysis**

[Features](#-key-features) • [Architecture](#-architecture) • [Installation](#-installation) • [Usage](#-usage) • [Team](#-team)

---

## 🔗 Original Contributions

- **IMAS Backend:** [pavithrakumar22/IMAS_backend](https://github.com/pavithrakumar22/IMAS_backend)
- **IMAS Frontend:** [pavithrakumar22/IMAS_frontend](https://github.com/pavithrakumar22/IMAS_frontend)

---

## 🩺 Introduction

**IMAS (Intelligent Medical Assistance System)** is an AI-powered platform designed to help users understand their symptoms and receive structured medical insights. By leveraging advanced AI agents, IMAS simplifies medical complexity through:

- **Translation** of symptoms into medical language
- **Classification** of severity levels
- **Diagnosis** generation with multiple perspectives
- **Doctor recommendations** based on symptoms
- **Report generation** with simplified explanations

The goal is to make healthcare guidance **accessible**, **understandable**, and **safe** for all users, regardless of their medical background or native language.

---

## ✨ Key Features

- 🤖 **AI Agent Pipeline** – End-to-end medical guidance through intelligent agents
- 🛡️ **Safety Guardrails** – Validated responses to ensure user safety
- 🔄 **LangChain + LangGraph** – Controlled agent workflows for reliable processing
- 🌐 **Multilingual Support** – Built-in translation without extra downloads
- 👨‍⚕️ **Doctor Interview Simulation** – Refines diagnoses through interactive questioning
- 📄 **Medical Report Generation** – Clean, structured reports with simplified explanations
- 🩻 **X-Ray Analysis** – Image-based symptom detection using TorchXRayVision

---

## 🏗️ Architecture

![IMAS Architecture](./IMAS_frontend/public/archi.png)

The system uses a multi-agent architecture where each agent has a specific role in the diagnostic pipeline. User inputs flow through translation, classification, diagnosis, simplification, and report generation stages.

---

## 🤖 AI Agents

### 1. Translation Agent 🌍

The translation agent enables support for multiple languages using the **Meta Seamless M4T** model.

**Key Functions:**
- Converts user input from native language to English for processing
- Translates final output back to user's original language
- Ensures accessibility for users from different regions
- No additional downloads required

**Model:** [facebook/seamless-m4t-v2-large](https://huggingface.co/facebook/seamless-m4t-v2-large)

---

### 2. Classification Agent 🚦

This agent acts as the "traffic controller" of the entire pipeline.

**Key Functions:**
- Analyzes symptoms and categorizes them into **Low**, **Medium**, or **High** severity
- Routes to appropriate diagnostic workflow based on risk level
- Prevents misinterpretation of serious symptoms
- Ensures appropriate handling of each case

---

### 3. Low-Level Agent 💚

Handles mild symptoms with quick, lightweight processing.

**Key Functions:**
- Generates simple diagnosis and explanation
- Simplifies medical content into easy English
- Prepares final report quickly
- Best suited for common or non-critical conditions

---

### 4. Medium-Level Agent 💛

Handles moderate symptoms requiring more thorough evaluation.

**Key Functions:**
- Identifies multiple relevant doctors/specialists
- Gathers diagnoses from each specialist
- Merges all responses into combined diagnosis
- Simplifies content and creates structured report

---

### 5. High-Level Agent ❤️

Used for high-risk symptoms requiring immediate professional attention.

**Key Functions:**
- Focuses on recommending correct doctor or specialist
- Minimizes AI guesswork for serious conditions
- Redirects critical cases to professionals
- Ensures patient safety by avoiding unnecessary predictions

---

### 6. Simplification Agent 📝

Bridges the gap between medical jargon and user understanding.

**Key Functions:**
- Rewrites complex medical terms into simple English
- Removes jargon and restructures sentences
- Keeps only essential details
- Used across all severity levels

---

### 7. Report Generator 📋

Compiles the entire journey into a comprehensive document.

**Key Functions:**
- Includes classification results and diagnoses
- Lists doctor suggestions and recommendations
- Provides simplified explanations
- Creates structured, shareable medical report

---

## 🩻 TorchXRayVision Integration

**TorchXRayVision** enables IMAS to process medical images alongside text inputs.

**Features:**
- Computes probability of abnormalities in chest X-ray images
- Passes probabilities to agent pipeline for interpretation
- Forwards X-ray-indicated symptoms to classification agent
- Supports both text and image-based medical inputs

---

## 🚀 Installation

### Prerequisites

- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/pavithrakumar22/IMAS_backend.git
cd IMAS_backend

# Install dependencies
npm install

# Start the server
nodemon server.js
```

### Frontend Setup

```bash
# Clone the repository
git clone https://github.com/pavithrakumar22/IMAS_frontend.git
cd IMAS_frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

---

## 🛠️ Configuration

### Backend `.env`

```env
PORT = 5000
MONGODB_URI = your_mongodb_connection_string
CLERK_SECRET_KEY = your_clerk_secret_key
LANGGRAPH_API_KEY = your_langgraph_api_key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY = your_clerk_publishable_key
CLERK_WEBHOOK_SECRET = your_clerk_webhook_secret
NEXT_PUBLIC_API_URL = http://localhost:5000
GOOGLE_API_KEY = your_google_api_key
GEMINI_API_KEY = your_gemini_api_key
GEMINI_API_KEY2 = your_gemini_api_key_2
GEMINI_API_KEY3 = your_gemini_api_key_3
```

### Frontend `.env`

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY = your_clerk_publishable_key
CLERK_SECRET_KEY = your_clerk_secret_key
CLERK_WEBHOOK_SECRET = your_clerk_webhook_secret
NEXT_PUBLIC_API_URL = http://localhost:5000
NEXT_PUBLIC_GEMINI_CHAT_API = your_gemini_chat_api_key
```

---

## 📖 Usage

1. **Start the backend server** on port 5000
2. **Launch the frontend** development server
3. **Access the application** at `http://localhost:3000`
4. **Enter symptoms** or upload X-ray images
5. **Receive diagnosis** and simplified medical report

---

## 🛠️ Tech Stack

### Frontend
- Next.js
- React
- Tailwind CSS
- Clerk Authentication

### Backend
- Node.js
- Express.js
- MongoDB
- LangChain
- LangGraph
- FlaskAPI
- RESTAPI

### AI/ML
- Google Gemini AI
- Meta Seamless M4T
- TorchXRayVision

---

## 👥 Team

- Pannala Apuroop Reddy - [@Appu-Reddy](https://github.com/Appu-Reddy) |
- Putta Rishith Reddy - [@PuttaRishith0608](https://github.com/PuttaRishith0608) |
- Pavithra Kumar Sahu - [@pavithrakumar22](https://github.com/pavithrakumar22) |
- Pandit Vivek Kumar - [@Vivek17290](https://github.com/Vivek17290) |
- Pichapati Adi Aswath Reddy - [@aswath-reddy](https://github.com/aswath-reddy) |

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ⚠️ Disclaimer

IMAS is an AI-powered assistance tool and should **NOT** replace professional medical advice, diagnosis, or treatment. Always consult with qualified healthcare providers for medical concerns.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**Made with ❤️ by the IMAS Team**