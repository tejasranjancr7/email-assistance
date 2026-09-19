# 📧 AI Email Writer Assistant

An intelligent, full-stack email reply generator powered by **Spring Boot 3**, **Groq AI**, **React + Vite**, and a **Chrome Extension** for direct Gmail integration.

---

## 🌟 Features

- ⚡ **Ultra-fast AI Generation**: Powered by Groq's high-speed LLM inference (defaults to `qwen/qwen3.8-27b`, easily configurable to other Groq models).
- 🎯 **Tone Customization**: Generate replies with customized tones (*Professional*, *Casual*, *Friendly*, etc.).
- 🌐 **Modern React Frontend**: Clean, responsive Material-UI interface with single-click clipboard copying.
- 🧩 **Chrome Extension (Gmail Integration)**: Injects an AI assistant button directly inside Gmail's compose window.
- 🔒 **Secure Configuration**: API keys and models managed safely through `.env` and `application.yml` (never hardcoded).

---

## 🏗️ Architecture & Modules

```text
email-writer/
├── email-writer-sb/       # ☕ Spring Boot 3 Backend (Java 21+, WebClient, Groq AI API)
├── email-writer-react/    # ⚛️ React 18 + Vite + Material-UI Web Frontend
├── email-writer-ext/      # 🧩 Chrome Extension (Manifest V3) for Gmail
└── hello-world-ext/       # 🧪 Starter extension for testing/learning
```

---

## 🛠️ Tech Stack

### Backend
- **Java 21+**
- **Spring Boot 3.4.1** (Spring Web, Spring WebFlux `WebClient`)
- **Lombok**
- **Jackson**
- **spring-dotenv** (automatic `.env` loading)
- **Groq Cloud API** (OpenAI-compatible chat completions; defaults to `qwen/qwen3.8-27b`, supports `openai/gpt-oss-20b`, etc.)

### Frontend
- **React 18**
- **Vite 6**
- **Material UI (MUI v6)**
- **Axios**

### Browser Extension
- **Chrome Extensions (Manifest V3)**
- **Vanilla JavaScript & CSS**

---

## 📋 Prerequisites

Before running the project, make sure you have:
1. **JDK 21 or higher** (`java -version` & `javac -version`)
2. **Node.js (LTS version)** & **npm** (`node -v` & `npm -v`) — *Required for React frontend*
3. **Groq API Key** (Get free key from [console.groq.com](https://console.groq.com))

---

## 🚀 Getting Started

### 1. Backend Setup (`email-writer-sb`)

1. Navigate to the backend directory:
   ```bash
   cd email-writer-sb
   ```

2. Create a `.env` file in `email-writer-sb/`:
   ```properties
   GROQ_KEY=gsk_your_groq_api_key_here
   # Optional: specify a custom model (defaults to qwen/qwen3.8-27b)
   # GROQ_MODEL=openai/gpt-oss-20b
   ```

3. Configure `src/main/resources/application.yml` (already configured):
   ```yaml
   spring:
     application:
       name: email-writer-sb

   groq:
     api:
       url: https://api.groq.com/openai/v1/chat/completions
       key: ${GROQ_KEY:${GROK_KEY}}
       model: ${GROQ_MODEL:qwen/qwen3.8-27b}
   ```

4. Run the Spring Boot application:
   - **Windows (PowerShell):**
     ```powershell
     .\mvnw.cmd spring-boot:run
     ```
   - **Linux / macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```

   The backend will be live at `http://localhost:8080`.

---

### 2. Frontend Setup (`email-writer-react`)

1. Navigate to the frontend directory:
   ```bash
   cd email-writer-react
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```

   The frontend will be live at `http://localhost:5173`.

---

### 3. Chrome Extension Installation (`email-writer-ext`)

1. Open Google Chrome and navigate to `chrome://extensions`.
2. Turn on **Developer mode** (toggle in the top-right corner).
3. Click **Load unpacked**.
4. Select the `email-writer-ext` folder from this repository.
5. Open [Gmail](https://mail.google.com), hit reply or compose an email, and use the AI generation assistant button directly in the editor toolbar.

---

## 📡 API Reference

### Generate Email Reply

- **Endpoint:** `POST /api/email/generate`
- **Headers:** `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "emailContent": "Hi, could we reschedule our meeting to tomorrow afternoon at 2 PM?",
    "tone": "professional"
  }
  ```

- **Supported Tones:**
  - `professional`
  - `casual`
  - `friendly`
  - *(or leave empty for neutral/default)*

- **Sample cURL Request:**
  ```bash
  curl -X POST http://localhost:8080/api/email/generate \
    -H "Content-Type: application/json" \
    -d '{"emailContent": "Hi Team, when will the release be ready?", "tone": "professional"}'
  ```

- **Sample PowerShell Request:**
  ```powershell
  Invoke-RestMethod -Method POST -Uri "http://localhost:8080/api/email/generate" `
    -ContentType "application/json" `
    -Body '{"emailContent": "Hi, can you provide the project update by today?", "tone": "professional"}'
  ```

- **Sample Response:**
  ```text
  Dear [Name],

  I am currently working on compiling the latest project updates and will have them sent over to you by the end of the day today. If there are any specific aspects you would like highlighted, please let me know.

  Best regards,
  [Your Name]
  ```

---

## 🔒 Security Best Practices

- Never commit your `.env` file containing secrets.
- `.env` and `.idea/` are already added to `.gitignore`.
- If an API key is ever exposed publicly, immediately rotate/regenerate it at [Groq Console](https://console.groq.com/keys).

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
