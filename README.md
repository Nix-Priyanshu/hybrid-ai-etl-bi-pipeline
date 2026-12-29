# 🚀 Hybrid AI-ETL-BI Pipeline

An end-to-end, local-first automated data engineering, business intelligence, and agentic AI platform. This system ingests live market telemetry into a relational SQLite database, compiles formatted corporate Excel deliverables, powers a live-refreshing Power BI DAX dashboard, and enables natural-language querying via a dual-LLM **LangGraph** router in Streamlit.

<img width="3292" height="3408" alt="nix-priyanshu-hybrid-ai-etl-bi-pipeline-diagram" src="https://github.com/user-attachments/assets/b73b9914-260d-4ee1-a2fb-42bd9dd64694" />

---

## 🏗️ System Architecture

```text
[External Forex API] ──(ISP Fallback Guardrail)──► [SQLite DB: company_data.db]
                                                          │
         ┌────────────────────────────────────────────────┼────────────────────────────────────────────────┐
         ▼                                                ▼                                                ▼
 generate_report.py                               export_for_bi.py                         hybrid_rag_sql_agent.py
         │                                                │                                                │
         ▼                                                ▼                                       ┌────────┴────────┐
Client_Financial_Report.xlsx                    bi_feed_*.csv (Staging)                    [Groq SQL Node]   [Gemini RAG Node]
                                                          │                                       └────────┬────────┘
                                                          ▼                                                │
                                          Enterprise_Analytics_Dashboard.pbix                              ▼
                                                  (Power BI + DAX)                                 Streamlit UI (app.py)



🛠️ Key Engineering Components

1. Fault-Tolerant ETL Ingestion (fetch_live_api.py & db_test.py)
	• Validates HTTP Content-Type headers and payload byte lengths before JSON parsing to guard against network or ISP HTML captive-portal intercepts.
	• Automatically engages a fallback telemetry generator (SIMULATED_FEED) so downstream analytics never break during network outages, followed by schema integrity checks (db_test.py).
2. Automated Excel & Zero-Driver BI Staging (generate_report.py & export_for_bi.py)
	• Programmatically generates multi-tab, corporate-styled .xlsx ledgers (Client_Financial_Report.xlsx) using openpyxl with zero local Excel dependencies.
	• Decouples Power BI from direct database locking by exporting clean UTF-8 .csv staging feeds (bi_feed_client_leads.csv, bi_feed_live_forex_rates.csv).
3. Executive Power BI Dashboard (Enterprise_Analytics_Dashboard.pbix)
	• Uses Power Query schema enforcement and cross-table DAX measures (CALCULATE, TOPN) to dynamically convert USD client budgets into live INR valuations.
4. Dual-LLM Hybrid Agent (hybrid_rag_sql_agent.py, ai_analyst_agent.py, app.py)
	• Semantic Router (Groq – openai/gpt-oss-120b): Routes natural-language queries in Streamlit between structured database analytics (SQL) and unstructured documentation retrieval (RAG).
	• Self-Correcting Text-to-SQL: Extracts live schemas from sqlite_master, enforces read-only SELECT security guardrails, and loops failed queries back for self-correction (capped at 3 retries).
	• Vector RAG (Gemini Embeddings + NumPy): Embeds Markdown engineering docs via models/gemini-embedding-001 and ranks context matches using exact NumPy cosine similarity.
5. Single-Command Orchestrator (master_pipeline.py)
	• Executes the full ingestion, Excel reporting, and BI staging workflow sequentially in ~4.5 seconds.



🚀 Key Capabilities
• Automated ETL Orchestration (master_pipeline.py): Single-command execution managing API extraction, schema validation (db_test.py), BI staging exports, and formatted reporting.
• Resilient API Ingestion (fetch_live_api.py): Pulls live foreign exchange rates and client lead metrics with built-in error handling and fallback guardrails.
• Zero-Driver BI Staging (export_for_bi.py): Decouples Power BI (Enterprise_Analytics_Dashboard.pbix) from direct database locking by generating clean, flat CSV staging feeds (bi_feed_client_leads.csv, bi_feed_live_forex_rates.csv).
• Executive Excel Automation (generate_report.py): Programmatically builds styled, multi-sheet corporate financial deliverables (Client_Financial_Report.xlsx).
• Hybrid Agentic AI (ai_analyst_agent.py, hybrid_rag_sql_agent.py, app.py): A Streamlit interface powered by a LangGraph/dual-LLM router that dynamically routes user questions between read-only Text-to-SQL queries and Document RAG.



📂 Repository Structure

etl_hybrid_pipeline/
├── master_pipeline.py                    # End-to-end ETL & reporting orchestrator (~4.5s runtime)
├── fetch_live_api.py                     # Live API ingestion with ISP captive-portal fallback
├── db_test.py                            # SQLite schema & data integrity verification
├── export_for_bi.py                      # Driver-free CSV staging generator for Power BI
├── generate_report.py                    # Automated styled Excel report builder (OpenPyXL)
├── ai_analyst_agent.py                   # Standalone Text-to-SQL analyst logic
├── hybrid_rag_sql_agent.py               # Dual-LLM LangGraph router (Groq SQL + Gemini RAG)
├── app.py                                # Interactive Streamlit web application
├── company_data.db                       # Central SQLite relational store
├── bi_feed_client_leads.csv              # Power BI staging feed: client leads
├── bi_feed_live_forex_rates.csv          # Power BI staging feed: live forex rates
├── Client_Financial_Report.xlsx          # Automated executive Excel output
├── Enterprise_Analytics_Dashboard.pbix   # Interactive Power BI DAX executive dashboard
├── Phase 1 Engineering Documentation.md  # Phase 1: ETL & SQLite architecture specs
├── Phase 2 Engineering Documentation.md  # Phase 2: OpenPyXL & Power BI DAX specs
└── Phase 3 Engineering Documentation.md  # Phase 3: Dual-LLM LangGraph & RAG specs



⚙️ Quickstart

1. Clone the Repository & Install Dependenciesbash
git clone https://github.com
cd etl_hybrid_pipeline
python -m pip install requests openpyxl langgraph langchain-core langchain-groq langchain-google-genai numpy streamlit python-dotenv

2. Configure Environment Variables
Create a .env file in the project root:env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key

3. Run the Full ETL & Reporting Pipelinebash
python master_pipeline.py

4. Launch the AI Data Analyst Interfacebash
streamlit run app.py

---

