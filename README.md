# 🌾 Uzhavan AI (உழவன் AI)

[![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black&style=flat-square)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white&style=flat-square)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?logo=tailwindcss&logoColor=white&style=flat-square)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5.2-000000?logo=express&logoColor=white&style=flat-square)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-9.6-47A248?logo=mongodb&logoColor=white&style=flat-square)](https://www.mongodb.com/)
[![Groq API](https://img.shields.io/badge/Groq_Cloud-Llama_3-f55442?style=flat-square)](https://console.groq.com/)

**Uzhavan AI** (meaning *Farmer AI* in Tamil) is a bilingual (English & Tamil), AI-powered agricultural planning and decision-support platform built for farmers. By combining user farm profiles, real-time meteorological forecasts, and localized agricultural datasets via a **custom in-memory RAG (Retrieval-Augmented Generation) search engine**, Uzhavan AI generates tailormade recommendations, crop cultivation schedules, financial trackers, and interactive chat assistance to maximize crop yield and farmer profitability.

---

## 📋 Table of Contents
1. [Core Features](#-core-features)
2. [Project Architecture & User Flow](#-project-architecture--user-flow)
3. [The Custom RAG Engine](#-the-custom-rag-engine)
4. [Tech Stack](#-tech-stack)
5. [Project Structure](#-project-structure)
6. [Local Installation & Setup](#-local-installation--setup)
7. [Environment Variables](#-environment-variables)
8. [Pushing to GitHub](#-pushing-to-github)

---

## ✨ Core Features

*   **👤 Farm Profile Builder**: Farmers input specific parameters including land size (acres), soil type (Red, Black, Sandy, Clay, Loamy), water sources (Borewell, Rain-fed, Canal, River), available budget (INR), and experience level.
*   **💡 AI Crop Recommendation**: Uses the farm profile combined with RAG dataset evidence to recommend the top 10 most suitable crops ranked by suitability score. Each recommendation details expected profits, required investment, risk levels, and water requirements.
*   **📊 Side-by-Side Crop Comparison**: Allows farmers to select up to 3 crops and compare their economic and cultivation parameters (investment, harvest duration, risk, and suitability) in a clean comparison table.
*   **📅 Dynamic Crop Planner**: Generates a detailed step-by-step cultivation roadmap showing acre allocation, sowing schedule, irrigation plan, fertilizer schedule, and harvest timelines.
*   **📋 Farm Activity Tracker**: An interactive task tracker categorized by growth stage (Land Prep, Planting, Growing, Flowering, Harvesting). Farmers can check off completed tasks, record notes, and upload photos.
*   **📉 Smart Expense Tracker**: Tracks actual spending against predicted crop budgets. Displays budget utilization metrics, budget health alerts, and visual breakdowns using dynamic **Recharts** graphs (pie charts for categories, bar charts comparing real vs. AI predicted profits).
*   **💬 Dual-Language AI Voice Assistant**: A chat assistant powered by Llama 3.3 70B that answers cultivation queries in English and Tamil. Implements browser-based **Speech-to-Text (Voice input)** and **Text-to-Speech (Mute/Unmute audio read-aloud)**.
*   **🌦️ Dashboard & Weather Integration**: Offers location-based weather statistics (temperature, humidity, wind, and rainfall predictions) and displays proactive meteorological alerts (e.g. heavy rain warnings).

---

## 🔄 Project Architecture & User Flow

The diagram below details how data flows through the application during a crop recommendation or chat request:

```mermaid
graph TD
    A[Farmer User] -->|1. Setup Profile| B(React Frontend)
    B -->|2. Request Recommendations| C[Express Backend]
    C -->|3. Query Local Vectors| D[Custom RAG Engine]
    
    subgraph Local RAG Processing
        E[(PDF/XLS/CSV Datasets)] -->|Run indexBuilder.js| F[TF-IDF Embedding Space]
        F -->|Store| G[vectorstore/index.json]
        G -->|4. Cosine Similarity Match| D
    end

    D -->|5. Return Matches| C
    C -->|6. Compile Prompt + RAG Context| H[Groq Llama-3.1-8b-instant]
    H -->|7. Return Structured JSON| C
    C -->|8. Save to DB| I[(MongoDB Atlas)]
    C -->|9. Render Bilingual Recommendations| B
    B -->|10. View & Plan Crops| A
```

### Flow Walkthrough:
1.  **Registration & Profile Configuration**: The user signs up and configures their farm parameters.
2.  **Dataset Pre-processing**: PDF manuals, CSV yield data, and crop reports in the `uzhavan-backend/docs/` folder are tokenized, processed using a TF-IDF vectorizer, and stored as an index JSON file.
3.  **Context-Aware Request**: When a recommendation is requested, the backend performs a query match on this local index.
4.  **AI Inference**: The retrieved RAG context is appended to the user profile and sent to Groq Cloud. Llama 3.1 structures a bilingual response.
5.  **Tracking & Visualizations**: The user executes tasks in the Activity Tracker and adds expenses, which are saved in MongoDB and graphed in the Expense Tracker.

---

## 🧠 The Custom RAG Engine

Rather than relying on heavy Python libraries or cloud vector databases, Uzhavan AI utilizes a **pure JavaScript custom Vector Space Model** located in [embeddingService.js](file:///c:/Users/HAI/.gemini/antigravity-ide/scratch/uzhavan-ai/uzhavan-backend/services/rag/embeddingService.js):

*   **Tokenizer**: Normalizes strings, removes special characters, and splits texts into clean keyword arrays.
*   **TF-IDF Weighting**: Computes Term Frequency (TF) relative to chunk length and Inverse Document Frequency (IDF) using a smooth formula: $\text{IDF} = \ln(1 + \frac{N}{1 + \text{DF}})$.
*   **Cosine Similarity**: Measures vector similarity angles between user farm profile queries and indexed chunks:
    $$\text{Similarity}(A, B) = \frac{A \cdot B}{\|A\| \|B\|}$$

---

## 🛠️ Tech Stack

### Frontend
*   **React 19** & **Vite 8**
*   **Tailwind CSS** (for fully responsive, premium dashboard styling)
*   **React Router DOM v7** (navigation & route protections)
*   **Recharts 3** (SVG charts for expense analytics)
*   **React Icons** (modern sidebar & dashboard iconography)

### Backend
*   **Node.js** & **Express 5**
*   **Mongoose 9** (Object Data Modeling for MongoDB)
*   **Groq Cloud SDK & Axios** (Llama 3.1/3.3 integration)
*   **pdf-parse** & **xlsx** (for backend document processing & RAG building)

---

## 📂 Project Structure

```
uzhavan-ai/
├── public/                 # Public assets
├── src/
│   ├── components/         # Navigation, Sidebar, Route Protectors
│   ├── context/            # LanguageContext.jsx (English/Tamil translations)
│   ├── pages/              # Dashboard, Recs, Expenses, AI Assistant
│   ├── services/           # Axios API configuration
│   ├── App.jsx             # Main Router & view mappings
│   └── main.jsx            # Entry mount
├── uzhavan-backend/
│   ├── controllers/        # Express handlers (Auth, Expenses, Crops)
│   ├── docs/               # Agricultural PDFs, spreadsheets, and CSV files
│   ├── middleware/         # JWT Authentication verification
│   ├── models/             # Mongoose schemas (User, Expense, Tracker)
│   ├── routes/             # API routes definition
│   ├── services/
│   │   ├── rag/            # Embedding space, vector search, index builder
│   │   └── groq*.js        # Groq Llama Prompting & enrichments
│   ├── vectorstore/        # index.json output location
│   ├── server.js           # Server starter & RAG warmup
│   └── check_db.js         # Script to check MongoDB records
├── tailwind.config.js      # Styling design system tokens
├── vite.config.js          # Vite configurations
└── package.json            # Frontend scripts & dependencies
```

---

## 💻 Local Installation & Setup

### Prerequisites
*   [Node.js](https://nodejs.org/) (v18 or higher recommended)
*   [MongoDB Compass / Community Server](https://www.mongodb.com/try/download/community) (or a MongoDB Atlas URI)
*   [Groq API Key](https://console.groq.com/)

### 1. Clone the Project
```bash
git clone https://github.com/dhivya-shreetha-s/Uzhavan-AI.git
cd Uzhavan-AI
```

### 2. Configure Backend Environment
Navigate to the backend directory, duplicate the `.env.example` file, and name it `.env`:
```bash
cd uzhavan-backend
cp .env.example .env
```
Fill in the values inside `.env` with your actual MongoDB connection string and Groq/Weather/News API keys (see [Environment Variables](#-environment-variables)).

### 3. Install Backend Dependencies & Build the RAG Index
Install required backend modules, then execute the indexing script to build your local RAG search index from the PDF/CSV files in the `docs` folder:
```bash
npm install
node services/rag/indexBuilder.js
```
*Note: This generates `uzhavan-backend/vectorstore/index.json` (approx. 110MB) which handles the AI database retrieval. This file is ignored by Git.*

### 4. Start the Backend Server
Run the backend in development mode (starts on port `5000` by default):
```bash
npm run dev
```

### 5. Install Frontend & Run locally
Open a new terminal window, return to the root folder, install packages, and start the Vite server:
```bash
cd ..
npm install
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔑 Environment Variables

The backend requires a `.env` file containing:

```env
MONGO_URI=your_mongodb_connection_uri
PORT=5000
JWT_SECRET=your_jwt_secret_token
GROQ_API_KEY=your_groq_api_token
OPENWEATHER_API_KEY=your_openweathermap_api_key
GNEWS_API_KEY=your_gnews_api_key
```

---

## 🚀 Pushing to GitHub

To upload the project code to your target GitHub repository, execute the following commands in the project root folder:

1.  **Initialize Git**:
    ```bash
    git init
    ```
2.  **Verify Ignores**:
    Confirm that `node_modules`, `.env`, and `uzhavan-backend/vectorstore/index.json` are excluded (this prevents pushing API keys or files over GitHub's 100MB upload limit).
3.  **Add and Commit Files**:
    ```bash
    git add .
    git commit -m "Initial commit: Uzhavan AI agricultural portal with custom RAG"
    ```
4.  **Set Remote & Push**:
    ```bash
    git branch -M main
    git remote add origin https://github.com/dhivya-shreetha-s/Uzhavan-AI.git
    git push -u origin main --force
    ```
