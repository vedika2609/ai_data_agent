# 🧠 AI Data Agent — Multi-Agent System for Intelligent Data Insights

> A multi-agent data intelligence system that connects **natural language** to **enterprise data** — enabling querying, reasoning, and visualization across structured and unstructured data sources.

---

## 🚀 Overview

The **AI Data Agent** is a multi-agent workflow designed to automate enterprise research and decision-making by combining **data retrieval, reasoning, visualization**, and **insight synthesis**.

The system coordinates specialized agents — each focused on a distinct cognitive task — to collaboratively answer complex business queries such as:

> “Identify our pending deals, research if they may be experiencing regulatory changes, and provide a new value proposition for each customer.”

This project represents a practical implementation of **autonomous data reasoning** — a direction I’m exploring as a **Data PM at Arcesium (Aquata)**.

---

## 🧩 Architecture

The workflow is orchestrated using **LangGraph**, which manages agent coordination and state transitions.

### **Agent Graph Overview**
```
__start__ → planner → executor → { web_researcher | cortex_researcher | chart_generator } → chart_summarizer → synthesizer → __end__
```

Each agent contributes to a distinct layer of reasoning:

| Agent | Role | Key Capabilities |
|-------|------|------------------|
| 🧭 **Planner** | Interprets the query and defines execution flow | Uses task decomposition via LangGraph |
| ⚙️ **Executor** | Manages agent orchestration | Routes sub-tasks dynamically |
| 🌐 **Web Researcher** | Gathers external context | Integrates **Tavily Search** |
| 🧮 **Cortex Researcher** | Queries Snowflake data | Uses **Cortex Analyst** & **Cortex Search** |
| 📊 **Chart Generator** | Produces visual insights | Uses **python_repl_tool** |
| ✍️ **Chart Summarizer** | Summarizes visual results | Generates executive-ready summaries |
| 💡 **Synthesizer** | Combines insights into a cohesive narrative | Creates decision-level recommendations |

---

## 🧠 Example Use Case

### **Query**
```text
Identify our pending deals, research if they may be experiencing regulatory changes, and using the meeting notes for each customer, provide a new value proposition for each given the regulatory changes.
```

### **Synthesized Response**
```markdown
Here is a summary of pending deals, regulatory updates, and tailored value propositions:

1. **GrowthStart Up** ($100,000, Enterprise Suite)
   - Regulatory Changes: Facing stricter data privacy and cybersecurity norms.
   - New Value Proposition: Highlight compliance-ready API architecture and data encryption.

2. **HealthTech Solutions** ($120,000, Premium Security)
   - Regulatory Changes: New healthcare interoperability and cybersecurity mandates.
   - New Value Proposition: Emphasize HIPAA alignment and advanced data protection.

3. **UpgradeNow Corp** ($65,000, Analytics Pro)
   - Regulatory Changes: Upcoming AI compliance frameworks.
   - New Value Proposition: Promote Analytics Pro’s compliance-aware BI models.
```

---

## ⚙️ Tech Stack

| Component | Technology |
|------------|-------------|
| Agent Orchestration | **LangGraph** |
| LLM Integration | **LangChain + OpenAI APIs** |
| Data Access | **Snowflake + Cortex Analyst + Cortex Search** |
| Observability | **OpenTelemetry** |
| Evaluation & Feedback | **TruLens** |
| Web Research | **Tavily API** |
| Visualization | **Python REPL Tool** |

---

## 📈 Evaluation Metrics

Evaluated using **TruLens** for reasoning and output quality:

| Metric | Score | Description |
|--------|--------|-------------|
| 🟢 **Answer Relevance** | **0.89** | Measures alignment with query intent |
| 🟡 **Context Relevance (w/ CoT)** | **0.67** | Captures reasoning groundedness |
| ⚙️ **Average Latency** | ~149s | Execution time across agent pipeline |

---

## 🧰 Setup & Installation

### **1. Clone the Repository**
```bash
git clone https://github.com/vedika2609/ai_data_agent.git
cd ai_data_agent
```

### **2. Create a Virtual Environment**
```bash
python -m venv venv
source venv/bin/activate
```

### **3. Install Dependencies**
```bash
pip install -r requirements.txt
```

### **4. Set Environment Variables**
```bash
export OPENAI_API_KEY="your_openai_key"
export TAVILY_API_KEY="your_tavily_key"
export SNOWFLAKE_USER="username"
export SNOWFLAKE_PASSWORD="password"
export SNOWFLAKE_ACCOUNT="account_identifier"
export TRULENS_OTEL_TRACING = "trulens_otel_tracing"
```

### **5. Run the Agent Workflow**

## 🏅 Certification

This project was developed as part of the **LangChain + LangGraph Developer Track (DeepLearning.AI)**  
🎓 [View Certificate →](https://learn.deeplearning.ai/accomplishments/310e3822-a2f1-4fc2-80c7-40bb603bd630?usp=sharing)

---

## 💬 Reflections

As a **Data PM building Aquata**, this project deepened my understanding of how multi-agent reasoning, observability, and metric-driven evaluation shape the future of **AI-native data products**.

> “The next generation of PMs won’t just manage data products — they’ll design intelligent systems that think in data.”

---

## 🌐 Links

- 🔗 **GitHub Repo:** [vedika2609/ai_data_agent](https://github.com/vedika2609/ai_data_agent)  
- 🧾 **Certificate:** [DeepLearning.AI LangGraph Course](https://learn.deeplearning.ai/accomplishments/310e3822-a2f1-4fc2-80c7-40bb603bd630?usp=sharing)

---

**Author:** [Vedika Gupta](https://www.linkedin.com/in/vedika26gupta/)  
**Role:** Product Manager – [Aquata](https://aquata.ai), [Arcesium](https://www.arcesium.com)  
**Focus:** Data & AI Product Management
