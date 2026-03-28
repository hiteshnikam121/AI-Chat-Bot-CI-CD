# AI-Powered Web Application with LLM Fine-Tuning, CI/CD Automation & Vibe-Coding

An end-to-end AI-powered chat application that connects a **fine-tuned GPT-4o model** (via Azure Foundry) to a **React web app**, with a fully automated **CI/CD pipeline** deploying to AWS S3 static hosting.

## Architecture Overview

The project spans four key stages:

### 1. Data Generation
- **ChatGPT** is used to generate **synthetic training data** in JSON/CSV format.
- This data serves as the foundation for fine-tuning a custom LLM.

### 2. Model Fine-Tuning (Azure Foundry)
- A **base GPT-4o model** is fine-tuned on the synthetic dataset using **Azure AI Foundry**.
- The resulting **fine-tuned custom model** is deployed as an **API endpoint** on Azure OpenAI.

### 3. Application Development
- A **React web app** is built using **Vibe-Coding with Antigravity** (AI-assisted development).
- The app provides a multi-session **chat interface** that streams responses from the Azure OpenAI endpoint in real time.
- Users configure their Azure credentials (endpoint, deployment name, API key) through an in-app settings modal.
- Chat sessions and configuration are persisted locally in the browser via `localStorage`.

### 4. CI/CD Pipeline & Deployment
- Code is pushed to a **GitHub repository**.
- **AWS CodePipeline** picks up changes and triggers **AWS CodeBuild**, which:
  - Installs dependencies (`npm ci`)
  - Builds the production bundle (`npm run build` via Vite)
  - Outputs artifacts to the `dist/` directory
- The built artifacts are deployed to an **AWS S3 bucket** configured for **static website hosting**.

## Tech Stack & Skills

| Area | Technologies & Skills |
|------|----------------------|
| **AI / LLM** | OpenAI GPT-4o, Azure AI Foundry, Model Fine-Tuning, Synthetic Data Generation, Prompt Engineering |
| **Frontend** | React 19, JavaScript (JSX), Vite 7, HTML5, CSS3 |
| **Backend (optional)** | Node.js, Express, OpenAI SDK (`AzureOpenAI`) |
| **API Integration** | Azure OpenAI REST API, Server-Sent Events (SSE) streaming, Chat Completions API |
| **CI/CD** | AWS CodePipeline, AWS CodeBuild, `buildspec.yml` |
| **Cloud & Hosting** | AWS S3 (Static Hosting), Azure Cognitive Services |
| **Dev Tools** | Git, GitHub, ESLint 9, npm, Vibe-Coding (Antigravity) |

## Project Structure

```
├── index.html              # HTML entry point
├── vite.config.js          # Vite dev server configuration
├── package.json            # Dependencies and scripts
├── buildspec.yml           # AWS CodeBuild pipeline spec
├── eslint.config.js        # ESLint configuration
├── src/
│   ├── main.jsx            # React entry point
│   ├── App.jsx             # Core app logic, state management, Azure API streaming
│   ├── App.css             # App-level styles
│   ├── index.css           # Global styles
│   └── components/
│       ├── ConfigModal.jsx # Azure credentials & bot configuration modal
│       ├── Sidebar.jsx     # Chat session management sidebar
│       ├── TopBar.jsx      # Header with connection status & actions
│       ├── ChatMessages.jsx# Chat message display with streaming support
│       └── ChatInput.jsx   # User input with suggestion chips
└── server/
    ├── package.json        # Server dependencies
    └── index.js            # Optional Express proxy for Azure OpenAI
```

## Features

- **Streaming Chat** — Real-time token-by-token response rendering via SSE
- **Multi-Session Support** — Create, switch between, and manage multiple conversations
- **Configurable Bot** — Set custom bot name, system prompt, and Azure deployment details
- **Connection Testing** — Validate Azure credentials before saving
- **Local Persistence** — Config and chat history saved in browser localStorage
- **Responsive UI** — Dark-themed, modern chat interface

## Getting Started

### Prerequisites

- **Node.js** v18 or later
- An **Azure OpenAI** resource with a deployed model

### Run Locally

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

The app launches at **http://localhost:5173**. On first load, a configuration modal will prompt you to enter your Azure OpenAI endpoint, deployment name, and API key.

### Other Commands

| Command | Description |
|---------|-------------|
| `npm run build` | Build for production (outputs to `dist/`) |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |
| `npm run server` | Start the optional Express backend proxy |

## Deployment

The project is configured for **AWS CodePipeline + CodeBuild**. On every push to the connected GitHub branch:

1. CodeBuild installs dependencies and runs `npm run build`
2. The `dist/` output is deployed to an **S3 bucket** with static website hosting enabled

See `buildspec.yml` for the full build specification.
