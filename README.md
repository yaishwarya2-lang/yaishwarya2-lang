<div align="center">

# Aisshwarya Yadav

### I turn real-world problems into practical AI products.

**Product Owner · Business Analyst · AI Project Builder**
9+ years connecting business needs, users, and technology

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aisshwaryayadav24)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yaishwarya2@gmail.com)
[![Indore, India](https://img.shields.io/badge/Indore-India-4B5563?style=for-the-badge&logo=googlemaps&logoColor=white)](https://github.com/yaishwarya2-lang)

</div>

---

## 👋 About me

I combine product discovery and delivery experience with hands-on building of LLM, RAG and agent workflows. I don't build AI for its own sake. Every project starts with a user problem, a clear scope, and a plan for how to tell whether it works.

| 🎯 Product | 🤖 AI builder | 🤝 Delivery |
|---|---|---|
| Discovery, PRDs, user stories, backlog prioritization | RAG, agents, MCP, tool use, human-in-the-loop design | Agile/Scrum, UAT, release planning, stakeholder alignment |

---

## ✨ AI projects I've built

### ✈️ AeroMate: an MCP flight-booking agent with human approval
*My most recent project, built on the Model Context Protocol.*

A traveler searches for flights, the agent compares live options and recommends one, and **no booking runs until the traveler explicitly approves it**.

```mermaid
flowchart LR
    U["Traveler"] --> UI["Streamlit UI"]
    UI --> AG["Claude agent"]
    AG -->|search| MC["MCP client"]
    AG -->|book| HG{"Human approval"}
    HG -->|approved| MC
    MC --> MS["MCP server<br/>search_flights · book_flight"]
    MS --> API[("Live flight API")]
```

- **Why it matters:** an agent that can take consequential actions needs a checkpoint. The approval gate intercepts the booking tool before it executes.
- **Why MCP:** tools live in a separate server, so reasoning (the agent) and capability (the tools) stay independent, and new data sources can be added without touching the agent.
- **Product decisions:** moved from mock data to live prices, chose a guided form over free chat for structured search, and documented the real build problems and how I fixed them.
- **Built with:** Anthropic Claude · Model Context Protocol · Python · Streamlit · Sky-Scrapper API

[▶ Try the live app](https://yaishwarya2-lang-mcp-flight-agent-app-pgv6on.streamlit.app/) · [💻 View the code](https://github.com/yaishwarya2-lang/mcp-flight-agent)

---

### 📚 BrewLight RAG Agent
*Answers grounded in company documents.*

Ask questions about company documents and get answers based on retrieved content. The workflow says "I don't know" when the sources don't support an answer, instead of guessing.

- **Built with:** n8n · Pinecone · Google Gemini

[📖 Read the case study](https://yaishwarya2-lang.github.io/rag-agent-n8n/) · [💻 View the code](https://github.com/yaishwarya2-lang/rag-agent-n8n)

---

### 🎙️ PracticeLab AI: voice interview coach
*Practice interviews out loud and get feedback.*

Generates role-specific interview questions, listens to spoken answers, and uses AI to highlight strengths and areas to improve. Includes a deployed demo, an architecture diagram and a walkthrough.

[📖 Read the case study](https://yaishwarya2-lang.github.io/interview-practice-call-coach/) · [💻 View the code](https://github.com/yaishwarya2-lang/interview-practice-call-coach)

---

## 🔭 What I'm working on next

**AeroMate v2** extends the flight agent with memory for traveler preferences, a second MCP server, a planner that chains tools, tiered approvals, and an audit log of every action.

---

## 🧠 Product and delivery experience

Across 9+ years in product ownership, business analysis, project management and pre-sales, I've helped teams turn ambiguous needs into clear requirements and coordinate delivery across business and technical groups.

**Domains:** Adobe Experience Manager and content management · EDI · ERP and SAP Business One · e-commerce · business chat applications

**Product practice:** requirements discovery · user stories · PRDs and BRDs · process mapping · backlog prioritization · Agile/Scrum · UAT · release planning · stakeholder alignment

---

## 🛠️ Tools I work with

![Claude](https://img.shields.io/badge/Anthropic_Claude-191919?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-4F46E5?style=flat-square)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

---

## 📬 Let's connect

I'm interested in **AI product manager, product owner, and business analyst** roles where AI is applied to real workflows.

Explore a project and say hello. I'd love to hear how you decide when an AI agent needs a human in the loop.

<div align="center">

[LinkedIn](https://www.linkedin.com/in/aisshwaryayadav24) · [Email](mailto:yaishwarya2@gmail.com) · [GitHub](https://github.com/yaishwarya2-lang)

</div>
