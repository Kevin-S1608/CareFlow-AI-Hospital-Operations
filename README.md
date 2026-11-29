# 🏥 CareFlow AI

<p align="center">
  <img src="assets/careflow-banner.svg" alt="CareFlow AI — Predict, Optimize, Act" width="100%" />
</p>

<p align="center">
  <strong>An AI-powered hospital operations command center for predictive, proactive and explainable operational decisions.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Gemini-AI-8E75B2?logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Prototype-16A085" />
</p>

---

## 💡✨ The idea

Hospitals are dynamic environments. Patient arrivals fluctuate, queues build up, departments become overloaded and staff or room availability can change quickly. A dashboard that only reports the current situation may not be enough.

**CareFlow AI explores a more proactive approach:** turn operational data into forecasts, identify possible bottlenecks, explain contributing factors and let teams explore potential interventions before acting.

> **Predict → Explain → Recommend → Simulate → Evaluate**

## 🧭📌 At a glance

| ⚡ Challenge | 💡 CareFlow AI capability |
|---|---|
| 📈 Patient demand changes | Arrival and demand forecasting |
| ⏳ Queues begin to build | Queue-pressure and waiting-time insights |
| 🚧 A department becomes constrained | Bottleneck detection and root-cause explanations |
| 🧑‍⚕️ Resources are unevenly used | Staff and resource recommendations |
| 🧪 Teams need to compare possible actions | What-if and intervention simulation |
| 💬 Operational data is hard to interpret | Gemini-powered CareFlow Copilot |

## 🚀✨ Core capabilities

### 📊 Hospital operations dashboard
A unified view of patient arrivals, waiting patients, department workload, staff availability, consultation rooms, registration counters and resource utilization.

### 🔮 Predictive intelligence
Explore projected patient arrivals, peak periods, waiting-time trends, future queue pressure and potential resource shortages, with confidence and data-quality indicators.

### 🚦 Early warnings & bottleneck analysis
Surface operational pressure, identify where flow may become constrained, and explain contributing factors and possible downstream effects.

### 🤖 AI-assisted recommendations
Generate explainable suggestions around doctor, nurse, counter and room allocation, including the potential impact of leaving an issue unaddressed.

### 🧪 What-if & intervention simulation
Adjust demand, staffing, room availability and consultation duration to compare possible scenarios and projected operational outcomes.

### 🏥 Hospital digital twin
Visualize a simplified patient journey through registration, waiting, consultation, lab, pharmacy and discharge, alongside department load and resource pressure.

### 🚑 Emergency & priority scenarios
Explore emergency surges, priority-patient loads and staffing constraints in a controlled simulation environment.

### 💬 CareFlow Copilot
A Gemini-powered conversational layer that uses the current application context to help explain operational conditions and recommendations.

## 🗺️🔄 How the system fits together

```mermaid
flowchart TD
    A[Hospital / Demo Data] --> B[Operational State]
    B --> C[Metrics & Simulation]
    B --> D[Google Gemini]
    C --> E[Queue Pressure • Utilization • Waiting Time]
    D --> F[Explanations • Insights • Copilot]
    E --> G[Bottleneck & Risk Analysis]
    F --> G
    G --> H[Operational Recommendations]
    H --> I[What-if Simulation]
    I --> J[Evaluate Projected Impact]
    J --> K[Continuous Improvement]
```

## 🧰⚙️ Technology stack

| Technology | Role |
|---|---|
| React 19 | Interactive frontend |
| TypeScript | Type-safe application development |
| Vite | Development server and build tooling |
| CSS | Interface styling and responsive presentation |
| Google GenAI SDK / Gemini | AI reasoning and Copilot experience |
| Express | Server-side application support |
| npm | Dependency management |

## ⚙️💻 Run locally

### Prerequisites
- Node.js (compatible with the Vite version in the project)
- npm
- A Google AI Studio API key for Gemini-powered features

### 1. Clone the repository
```bash
git clone https://github.com/Kevin-S1608/CareFlow-AI-Hospital-Operations.git
cd CareFlow-AI-Hospital-Operations
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Review the included `.env.example` and follow its variable names. Add your own Gemini API key to a local `.env.local` file if required by the application.

**Never commit API keys or private credentials.**

### 4. Start the development server
```bash
npm run dev
```

Open the local URL printed by Vite in your terminal.

### 5. Create a production build
```bash
npm run build
```

## 🗂️🧩 Main application areas

The frontend is organized around operational views such as:

- 🏠 Overview and dashboard
- 🔮 Predictions and departments
- 🧑‍⚕️ Resource monitoring
- 🚧 Bottleneck analysis
- 🤖 Recommendations
- 🧪 Simulation lab
- 🏥 Hospital digital twin
- 🚑 Emergency mode
- 💬 CareFlow Copilot
- 🕒 Operational timeline

## 🧪🎬 Demo scenarios

| Scenario | What it helps explore |
|---|---|
| 🟢 Normal day | Balanced arrivals and resources |
| 🟡 Morning peak | Demand increase and queue growth |
| 🟠 Patient surge | Rapidly rising department pressure |
| 🔴 Staff shortage | Reduced capacity and resource constraints |
| 🚨 Emergency surge | Increased emergency and priority load |

## 🏆🎓 Project journey

CareFlow AI was developed during the **Gen AI Launchpad** at **S.A. Engineering College** by team **CODEX3**, with the goal of exploring how generative AI and operational simulation could support more proactive hospital management.

## 🔭🚀 Future directions

- 🔗 Integration with authorized hospital information systems
- 📚 Testing with suitable historical and real-time operational datasets
- 📈 More advanced forecasting and model evaluation
- 🌐 Multi-hospital operational views
- ⚙️ Improved resource optimization and intervention tracking
- 👥 Role-based dashboards for hospital operations teams

## 🔐🛡️ Important scope & safety note

CareFlow AI is an **operational decision-support prototype** intended for demonstration and exploration. It uses simulated/demo operational data and is **not a clinical system**. It does not diagnose conditions, recommend treatments or replace qualified healthcare professionals. Forecasts and simulated outcomes are estimates, not guarantees. Any real-world use would require appropriate validation, privacy safeguards, security review and clinical/operational governance.

## 👥🤝 Team

**🧑‍💻 CODEX3** · 🚀 Gen AI Launchpad · 🎓 S.A. Engineering College

---

<p align="center">
  <strong>CareFlow AI</strong><br/>
  <em>Predict. Optimize. Act.</em><br/><br/>
  If this project interests you, consider giving the repository a ⭐.
</p>
