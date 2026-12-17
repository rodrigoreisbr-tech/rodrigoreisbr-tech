# Rodrigo Reis

**AI Solutions & Automation Engineer · Head of IT | Data & AI · Vancouver, BC**

I take generative AI from idea to production for business teams, and I measure it in hours saved.
15+ years in data and software engineering, now leading technology, data and AI at an energy company. Based in Vancouver, BC (Canadian citizen).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rodrigoreisbr-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigoreisbr/)
[![Email](https://img.shields.io/badge/Email-rodrigo.reis12%40gmail.com-c14438?style=flat&logo=gmail&logoColor=white)](mailto:rodrigo.reis12@gmail.com)
![Location](https://img.shields.io/badge/Vancouver%2C%20BC-Canada-d52b1e?style=flat)

---

## Production AI I have shipped

Built as Head of IT | Data & AI at Simple Energy, an energy management company. The code belongs to the company and stays private, but I am happy to walk through the architecture, trade-offs and numbers in an interview.

| System | What it does | Result | Stack |
| --- | --- | --- | --- |
| **AI lead enrichment** | From a company name and tax ID, an LLM workflow assembles the company profile, likely decision makers and recent news for the sales development team | Research went from **90 minutes to about 2** per batch of 3 leads, saving **more than one working week per month** | Python, OpenAI API, enrichment APIs, Streamlit |
| **Transmission invoice validation** | Validates energy transmission invoices against grid operator data | From **21 days to a few hours**; the internal tool became a **product sold to external clients** | Python, AWS Lambda, S3, MySQL, Selenium |
| **Meeting notes to Salesforce** | Every 30 minutes, matches recorded sales meetings to the right account and opportunity (using participant email domains to avoid transcription errors) and writes the activity | Weekly decision report; deals without an open opportunity are flagged automatically | Python, Salesforce API |
| **Sales call QA with LLM-as-a-judge** | Scores every recorded sales development call against a fixed rubric (opening, discovery, objection handling, next step) | Weekly score, trend and coaching points per rep | Python, Anthropic Claude, Meetime API |
| **Customer and contract 360** | Single source of truth for customers, contracts and finance, refreshed every hour from the data hub, SAP, Salesforce and the ERP | **1,004 customers and 321 contracts** in one place | Python, FastAPI, React, TypeScript, SQL |
| **Sales performance platform** | Reconciles sales goals against invoiced revenue with dashboards and an exceptions view | Screens load in **35 to 65 ms** in production; found **68 duplicate invoices** on the way | FastAPI, React, TypeScript |
| **Agentic operations** | Scheduled Claude agents with MCP connectors for daily briefings, inbox and meeting triage, pre-meeting research and win/loss analysis | Sales playbook built from won vs. lost deals | Anthropic Claude, Model Context Protocol (MCP) |
| **AI First program** | Company-wide training on using AI for proposals, contracts, reporting, data analysis and customer service, with responsible use rules | Whole company trained | Workshops, playbooks |

## Building in public

Open-source projects that show the same patterns with public or synthetic data. Follow along:

- [ ] **energy-contract-copilot**: RAG agent over public energy regulation documents, built with LangGraph, exposed as an MCP server, with automated evals, tracing and cost per answer.
- [ ] **mcp-pncp**: MCP server for Brazil's public procurement data (PNCP), so any AI assistant can search and summarize government purchases.
- [ ] **llm-call-scoring**: LLM-as-a-judge harness for sales call quality, with synthetic transcripts, rubric versioning and agreement metrics against human scores.
- [ ] **meeting-notes-to-crm**: agent that links meeting notes to the right CRM account and opportunity, with confidence scores and human review.

## Earlier public work

| Repository | What it is |
| --- | --- |
| [GPT3-Question-Answering-API](https://github.com/rodrigoreisbr-tech/GPT3-Question-Answering-API) | 2023 interview-prep assistant on the OpenAI API with Streamlit, tracking tokens and cost per request |
| [data_science](https://github.com/rodrigoreisbr-tech/data_science) | Data analysis notebooks: PySpark, pandas, data cleaning and exploratory analysis |
| [-ifood-data-business-analyst-test](https://github.com/rodrigoreisbr-tech/-ifood-data-business-analyst-test) | iFood data analyst case: customer segmentation and campaign analysis |

## How I work

1. **Start from the business pain**, not from the model. Every project needs to save time, make money, or both.
2. **Ship a working v1 fast**, with the people who will use it.
3. **Harden for production**: tests, monitoring, cost tracking, guardrails and human review where it matters.
4. **Measure and teach**: report the result in hours or dollars, and train the team so the tool keeps being used.

## Tech stack

**AI:** OpenAI API · Anthropic Claude API · Claude Code · AI agents · Model Context Protocol (MCP) · prompt and context engineering · LLM evaluation

**Engineering:** Python · SQL · TypeScript · FastAPI · Streamlit · REST APIs · PostgreSQL · SQL Server · Oracle · Docker · Git

**Data and cloud:** Data pipelines (ETL/ELT) · data modeling · Power BI · PySpark · AWS (Lambda, RDS, Athena, EC2) · Microsoft Azure

**Business systems:** Salesforce · SAP · Microsoft 365

**Education:** MBA in Data Engineering (FIAP) · Bachelor of Information Systems
