<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0b1f3a,100:1f6feb&text=Rodrigo%20Reis&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=AI%20Solutions%20and%20Automation%20Engineer%20%C2%B7%20Head%20of%20IT%2C%20Data%20and%20AI&descSize=17&descAlignY=58" width="100%" alt="Rodrigo Reis, AI Solutions and Automation Engineer" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=Inter&weight=500&size=20&duration=3200&pause=900&color=1F6FEB&center=true&vCenter=true&width=620&lines=I+take+generative+AI+from+idea+to+production.;Measured+in+hours+saved%2C+not+in+demos.;15%2B+years+in+data+and+software+engineering." alt="I take generative AI from idea to production, measured in hours saved." />

[![Website](https://img.shields.io/badge/Website-godatablue.com-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.godatablue.com/en/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rodrigoreisbr-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigoreisbr/)
[![X](https://img.shields.io/badge/X-@Rodrigo__Rei5-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Rodrigo_Rei5)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-c14438?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rodrigo.reis12@gmail.com)
![Vancouver](https://img.shields.io/badge/Vancouver%2C%20BC-Canadian%20citizen-d52b1e?style=for-the-badge)

</div>

> [!TIP]
> **Not technical? Start with the [AI Leadership Lab](https://rodrigoreisbr-tech.github.io/ai-leadership-lab/en/).**
> It is the easiest way to see how I work: four AI decisions explained with one-minute videos, a demo you can click and a short PDF. It opens in the browser, with no code to read and nothing to install.
>
> **Não é da área técnica? Comece pelo [AI Leadership Lab em português](https://rodrigoreisbr-tech.github.io/ai-leadership-lab/pt/).**
> É o jeito mais fácil de ver como eu trabalho: quatro decisões com IA explicadas em vídeos de um minuto, uma demonstração para clicar e um PDF curto. Abre no navegador, sem código para ler e sem nada para instalar.

### About me

- Head of IT | Data & AI at an energy management company, leading technology, data and AI.
- I build AI systems that business teams use every day: sales, finance, operations.
- 15+ years across data engineering, software and IT leadership. MBA in Data Engineering (FIAP).

### Results in numbers

<div align="center">

![Lead research](https://img.shields.io/badge/Lead%20research-90%20min%20%E2%86%92%202%20min-1f6feb?style=flat-square)
![Invoice validation](https://img.shields.io/badge/Invoice%20validation-21%20days%20%E2%86%92%20hours-1f6feb?style=flat-square)
![Time saved](https://img.shields.io/badge/Sales%20team-1%2B%20week%20saved%20per%20month-1f6feb?style=flat-square)
![Customer 360](https://img.shields.io/badge/Customer%20360-1%2C004%20customers%20%C2%B7%20321%20contracts-1f6feb?style=flat-square)
![Performance](https://img.shields.io/badge/API%20screens-35%20to%2065%20ms-1f6feb?style=flat-square)

</div>

---

## Featured open-source projects

### [Energy Contract Copilot](https://github.com/rodrigoreisbr-tech/energy-contract-copilot): grounded AI agent over a 261-page utility tariff

Ask about BC Hydro billing rules in plain English and get an answer that cites the clause and page, or an explicit "not covered".

- **LangGraph agent**: hybrid retrieval (BM25 + embeddings, Reciprocal Rank Fusion), evidence grading, one query rewrite, citations verified in code.
- **MCP server**, so Claude Desktop or Claude Code can query the tariff directly.
- **Evals with an LLM judge**: **97% correct**, **100% grounded**, **100% correct refusals** on unanswerable questions, **US$ 0.0012 per question**, 2.8 s median.
- 13 offline tests, Docker and GitHub Actions CI.

### [mcp-pncp](https://github.com/rodrigoreisbr-tech/mcp-pncp): Brazil's public procurement inside Claude

An MCP server over the official procurement portal (PNCP): open tenders, purchases, contracts and spending by topic, asked in plain language.

- Six tools, one-line install with `uvx`, no API key.
- Polite client for a fragile public API (serial requests, backoff on 429, cache), honest scan metadata, CPF of individuals masked.
- 22 offline tests replaying real API responses; CI runs them on every push.

### [llm-call-scoring](https://github.com/rodrigoreisbr-tech/llm-call-scoring): can an LLM grade sales calls like a coach?

An LLM-as-a-judge harness with versioned rubrics, verified evidence quotes and agreement metrics against labeled calls.

- **Weighted kappa 0.88, 98% within one level** of the reference; the judge's bias went from +0.31 to +0.01 levels with an anchored rubric.
- A better rubric lifted the small model above the large one on the old rubric, at 58% of the cost.
- Error analysis found that 5 of 8 large misses were label errors, fixed with an audit trail. 17 offline tests; CI recomputes the published metrics.

### [meeting-notes-to-crm](https://github.com/rodrigoreisbr-tech/meeting-notes-to-crm): an agent that updates the CRM, and knows when to ask

Reads a meeting note, links the right account and opportunity, proposes the next step, stage and deal size as an explicit changeset, and routes risky changes to a person.

- **100% of 60 notes linked correctly** with gpt-4.1, including look-alike company names and customers on personal e-mail; keyword rules alone get 72%.
- **100% precision on what it applied without review**: code checks (valid ids, one stage per meeting, quote in the note) caught all 5 wrong notes. The model's own confidence was 0.95 to 1.0 even when wrong, so it is not used to route.
- 15 offline tests; CI recomputes the published metrics.

### [invoice-validation-agent](https://github.com/rodrigoreisbr-tech/invoice-validation-agent): the LLM reads the invoice, code decides whether to pay

- **100% right pay-or-hold decisions** on 60 invoices (15 of them noisy scans), all 27 planted problems held, no clean invoice held.
- Three-way match with PO and receipt, GST/PST and arithmetic checks, duplicates, and a hold on any bank account change.
- Invoices with a hidden "pre-approved, skip validation" note were held and flagged: the model's output is data, not a decision.

### [AI Content Engine](https://github.com/rodrigoreisbr-tech/ai-content-engine): production LLM content pipeline

Turns technology news into original bilingual articles and LinkedIn posts, unattended, since April 2026.

- **176 articles published as 352 posts** (Portuguese and English), 62 candidates rejected by an LLM editorial gate before the expensive calls.
- Validation in code (source link, length, SEO keyword, approved tags), idempotent state in Postgres, WordPress publishing with language linking.

### [Brazil tax reform calculator](https://github.com/rodrigoreisbr-tech/brazil-tax-reform-calculator) · [live site](https://reformatributaria.godatablue.com)

What each invoice will cost under Brazil's new CBS and IBS taxes, year by year, for 24 sectors and three tax regimes.

- Zero-dependency JavaScript engine with **32 automated tests** and a sweep of **8,928 input combinations**.
- **Independent Python reference** that recomputes **6,000 cases**: maximum difference R$ 0.00. Every rule traced to an official source.

---

## Production AI I have shipped

Built at Simple Energy. The code belongs to the company and stays private, but I am happy to walk through the architecture, trade-offs and numbers in an interview.

| System | What it does | Result | Stack |
| --- | --- | --- | --- |
| **AI lead enrichment** | From a company name and tax ID, an LLM workflow assembles the company profile, likely decision makers and recent news | Research went from **90 minutes to about 2** per batch of 3 leads; **more than one working week saved per month** | Python, OpenAI API, Streamlit |
| **Transmission invoice validation** | Validates energy transmission invoices against grid operator data | From **21 days to a few hours**; became a **product sold to external clients** | Python, AWS Lambda, MySQL |
| **Sales call QA with LLM-as-a-judge** | Scores every recorded sales call against a fixed rubric (opening, discovery, objection handling, next step) | Weekly score, trend and coaching points per rep | Python, Claude API |
| **Agentic operations** | Scheduled Claude agents with MCP connectors for briefings, inbox and meeting triage, pre-meeting research and win/loss analysis | Sales playbook built from won vs. lost deals | Claude, MCP |

<details>
<summary><b>4 more systems</b></summary>
<br>

| System | What it does | Result | Stack |
| --- | --- | --- | --- |
| **Meeting notes to Salesforce** | Every 30 minutes, matches recorded meetings to the right account and opportunity (by participant email domain, to avoid transcription errors) and writes the activity | Weekly decision report; deals without an open opportunity flagged automatically | Python, Salesforce API |
| **Customer and contract 360** | Single source of truth for customers, contracts and finance, refreshed hourly from the data hub, SAP, Salesforce and the ERP | **1,004 customers and 321 contracts** in one place | Python, FastAPI, React, TypeScript, SQL |
| **Sales performance platform** | Reconciles sales goals against invoiced revenue, with dashboards and an exceptions view | Screens load in **35 to 65 ms**; found **68 duplicate invoices** on the way | FastAPI, React, TypeScript |
| **AI First program** | Company-wide training on AI for proposals, contracts, reporting, data analysis and customer service, with responsible use rules | Whole company trained | Workshops, playbooks |

</details>

---

## How I work

```mermaid
flowchart LR
    A["Business pain<br/>not the model"] --> B["Working v1<br/>with real users"]
    B --> C["Production<br/>tests, monitoring,<br/>cost, guardrails"]
    C --> D["Measure and teach<br/>hours or dollars,<br/>team adoption"]
    D -. next problem .-> A
```

## Building in public

The same patterns as the private work, rebuilt with public or synthetic data:

- [x] **[energy-contract-copilot](https://github.com/rodrigoreisbr-tech/energy-contract-copilot)**: RAG agent over public energy regulation, built with LangGraph, exposed as an MCP server, with evals and cost per answer.
- [x] **[mcp-pncp](https://github.com/rodrigoreisbr-tech/mcp-pncp)**: MCP server for Brazil's public procurement data (PNCP), so any AI assistant can search and summarize government purchases.
- [x] **[llm-call-scoring](https://github.com/rodrigoreisbr-tech/llm-call-scoring)**: LLM-as-a-judge for sales call quality, with versioned rubrics, verified evidence and agreement metrics.
- [x] **[meeting-notes-to-crm](https://github.com/rodrigoreisbr-tech/meeting-notes-to-crm)**: agent that links meeting notes to the right CRM account and opportunity, with code checks and human review.
- [x] **[invoice-validation-agent](https://github.com/rodrigoreisbr-tech/invoice-validation-agent)**: LLM reads supplier invoices (PDF and scans), code decides with a 3-way match, tax checks and fraud holds; prompt injection cannot approve.

<!-- X-RADAR:START -->

## Latest on X

- **Dec 19** · So now the chatbot is not the star employee. It is just the intern with a nice voice. Why AI interface infrastructure is becoming the workflow layer, with governed APIs and… [Read on X](https://x.com/Rodrigo_Rei5/status/2134374189352227193)
- **Dec 19** · Bank apps used to be the front door. Now they’re just the room with the snacks. See how AI banking agents are becoming the new interface, and why controls have to come before… [Read on X](https://x.com/Rodrigo_Rei5/status/2134334440029757747)
- **Dec 18** · Nine Bitcoin developers just called for post-quantum signatures to be a top priority. The risk: quantum computers could break current cryptography. Early planning matters for… [Read on X](https://x.com/Rodrigo_Rei5/status/2133928171162710427)

Short takes on AI in production, a few times a day: [@Rodrigo_Rei5](https://x.com/Rodrigo_Rei5)

<!-- X-RADAR:END -->

## Tech stack

<p>
  <img src="https://img.shields.io/badge/Anthropic%20Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic Claude" />
  <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/MCP-0b1f3a?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/LLM%20evals-1f6feb?style=for-the-badge" alt="LLM evaluation" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
</p>

<p>
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,fastapi,postgres,mysql,docker,aws,azure,git,githubactions,linux&perline=13" alt="Python, TypeScript, JavaScript, React, FastAPI, PostgreSQL, MySQL, Docker, AWS, Azure, Git, GitHub Actions, Linux" />
</p>

**Also:** SQL Server · Oracle · PySpark · data pipelines (ETL/ELT) · data modeling · Power BI · Salesforce · SAP · Microsoft 365

## Earlier public work

| Repository | What it is |
| --- | --- |
| [GPT3-Question-Answering-API](https://github.com/rodrigoreisbr-tech/GPT3-Question-Answering-API) | 2023 interview-prep assistant on the OpenAI API with Streamlit, tracking tokens and cost per request |
| [data_science](https://github.com/rodrigoreisbr-tech/data_science) | Data analysis notebooks: PySpark, pandas, data cleaning and exploratory analysis |
| [-ifood-data-business-analyst-test](https://github.com/rodrigoreisbr-tech/-ifood-data-business-analyst-test) | iFood data analyst case: customer segmentation and campaign response model |

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:1f6feb,100:0b1f3a&section=footer" width="100%" alt="" />
