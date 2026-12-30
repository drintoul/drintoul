
# David R. Rintoul, CISSP

**AI Solutions Architect | Agentic AI with Guardrails, Data Governance and Security | CISSP, CDMP, CAIP**

I build AI systems that stay deployed: cited sources, access controls, audit logging, and operations that hold up after launch. I help agile companies implement AI with guardrails, with your data under your control.

Twenty-plus years across enterprise software, data systems and product leadership at Microsoft HQ in Redmond and Siemens HQs in Santa Clara and Munich, plus consulting at Disney, Charles Schwab and Evernorth. Based in Abbotsford, BC, relocating to Victoria, March 2027. Dual citizen (Canada & US), authorized to work in both countries without sponsorship.

## Featured Projects

### [Is It Canadian?](https://github.com/drintoul/is-it-canadian)
Evidence-grounded agentic AI that searches and scrapes authoritative sources, uses an LLM for classification, then deterministically verifies its cited evidence before accepting the result.

### [Local AI Stack](https://github.com/drintoul/local-ai-stack)
Self-hosted local AI stack in a single Docker Compose deployment: Ollama model inference, web scraping and Playwright browser automation exposed to agents over MCP, SearXNG search, and Langfuse observability. No outbound LLM calls.

### [Chatbot Concierge](https://github.com/drintoul/chatbot-concierge)
Self-hosted RAG chatbot that indexes a website once, then answers visitor questions from that persistent corpus through checkpointed LangGraph workflows, using local Ollama models and a self-hosted Firecrawl pipeline. Includes an embeddable chat widget and an audit log of every question and outcome.

### [Tableau XML Parse](https://github.com/drintoul/tableau-xml-parse)
Parses Tableau workbook XML to answer "where used?" for calculated fields across hundreds of unmanaged, unversioned workbooks: identifies formulas calculated differently in different workbooks and aligns published workbooks with the underlying schema columns, so database teams can assess downstream impact of schema changes before breaking dashboards.

### [IBM Data Science Capstone](https://github.com/drintoul/ibm-applied-data-science)
Geospatial clustering for CoreLife Eatery Florida site selection: geocoding, demographic and Foursquare venue data, clustered candidate neighbourhoods in Jacksonville, Orlando, South Florida and Tampa Bay.

### [Neighbourhood Similarity Finder](https://github.com/drintoul/neighbours)
Enter an address and find nearby neighbourhoods with a similar mix of amenities, ranked by cosine similarity over OpenStreetMap POI profiles. No API keys, no accounts, no quotas.

## What I'm Building

I designed, built and operate a self-hosted agentic AI platform for a live travel business. Access-controlled by design, not publicly exposed. It combines:

- Checkpointed LangGraph orchestration with planning, subagents and context management
- Human-in-the-loop review before publication
- 20+ Model Context Protocol (MCP) tools
- Retrieval-augmented generation (RAG) with required citations and source validation over curated sources: vendor websites and proprietary supplier information
- Qdrant vector search and Neo4j knowledge graphs
- Ollama local LLM inference on self-hosted GPU infrastructure
- Self-hosted web crawling and browser automation
- Langfuse observability across agent runs
- Docker-based deployment, zero-trust security

Travel advisor research that took hours now takes under 10 minutes.

## Security & Governance

Security is part of the architecture, not a compliance step added later. AI risk and deployment readiness means grounding versus invention, data access and who can reach it, audit logging, human approval before irreversible actions, behaviour when sources are missing or stale, and controls required before deployment.

At Disney, I built an AWS-hosted vulnerability pipeline correlating internal scan data with external threat intelligence to improve remediation prioritization.

## Technology

**Agentic AI Systems** Python, LangChain, LangGraph, MCP tool design, REST APIs and webhooks, RAG with required citations and source validation (embeddings and chunking for vector retrieval), prompt engineering, LLM platforms and APIs (Google Gemini, OpenAI-compatible), AI-assisted development (Muse, Devin (formerly Windsurf)), local LLM inference, web crawling and browser automation

**Data & Knowledge Systems** Neo4j knowledge graphs, Qdrant vector search, relational (SQL) and NoSQL databases, Jupyter notebooks

**Platform & Operations** AWS (Azure/GCP adaptable), Docker, Kubernetes, Linux, self-hosted GPU infrastructure, CI/CD, self-hosted Langfuse observability, zero-trust security

**Governance, Privacy & Responsible AI** CISSP, CDMP, CAIP; AI risk, model evaluation and deployment readiness, audit logging, privacy compliance in regulated environments (healthcare, finance)

## Background

- **Voyages By Dave** Founder & AI Platform Architect, self-hosted agentic system in production for a live travel business
- **Charles Schwab** Python XML tool answering "where used?" for Tableau calculated fields across hundreds of workbooks; Alteryx workflow redesign cut server load 84%
- **Evernorth** rebuilt data pipelines, reliability from about 65% to 99.9%; foundational graph databases
- **Disney** AWS vulnerability pipeline replacing busy work with automated correlation
- **WellCare** ML model predicting member non-renewal, 94% accuracy, 30% retention increase from targeted outreach; reclaimed 24% of expensive, over-requested Alteryx licenses
- **Microsoft** Senior Program Manager, Redmond HQ, restructured 200+ partner program; Senior Product Manager, OEM licensing
- **Siemens** Director of Alliances, Siemens HQs in Santa Clara and Munich, $3M incremental Microsoft software revenue; Senior Product Manager, lifecycle costs cut 66%
- **Diving & Hyperbaric Medicine** Operations & Safety Director, EMT, Certified Hyperbaric Technologist (CHT), Instructor Trainer; 150+ member volunteer program, average tenure 14 months, time-to-productivity 8 months to 3 months, zero-incident record across thousands of dives

## Current Study

- IBM Lead AI Transformation: Strategy, Governance & Execution Professional Certificate (December 2026 to January 2027)
- IBM RAG and Agentic AI Professional Certificate (in progress)

## Education & Credentials

- B.A.Sc., Computer Engineering, University of Waterloo. Co-op term: DataPrint Robotron, Dresden, Germany (1991), image database for Meissen porcelain
- CISSP | CDMP (Data Governance) | CAIP (AI Professional) | CSPO (Certified Scrum Product Owner) | Six Sigma Green Belt (General Industry, Villanova)
- KCNA (Kubernetes and Cloud Native Associate), The Linux Foundation, 2026
- FOIPPA Foundations certificate (BC); repeated HIPAA trainings (clinical and health insurance)
- AWS Certified AI Practitioner; Tableau Desktop Specialist
- Executive education (multi-month programs): MIT Professional Education Digital Transformation, Wharton Business Analytics, IBM Data Science Professional Certificate

## Elsewhere

[Website](https://davidrintoul.info) · [LinkedIn](https://www.linkedin.com/in/david-rintoul) · [Credly](https://www.credly.com/users/drintoul/badges/credly) · Résumés: [Technical](https://davidrintoul.info/resume.pdf) · [Victoria](https://davidrintoul.info/resume-victoria.pdf) · [Transformation](https://davidrintoul.info/resume-program.pdf) · [Cybersecurity](https://davidrintoul.info/resume-cybersecurity)
