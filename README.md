# my-ai-coding-roadmap
My AI Coding learning roadmap
# AI Coding Roadmap 2026 — Final

## Profile
- **Current:** Python basics (read simple code, limited practice)
- **Time:** 3 hours/day
- **Goal:** AI-Native Developer — AI writes, I direct / review / debug / architect
- **English:** Intermediate
- **Outcome:** Real projects → Income

## Intentional Skips
ML/DL from scratch, LeetCode/Algorithms, Frontend frameworks deep dive (React/Vue/Angular), C/C++/Java, Enterprise System Design, Advanced Math/Stats, CI/CD (for now), OAuth deep dive, Vector DB administration

## Stack
**Core:** Python 3.12+ | FastAPI | SQLite → PostgreSQL | Pydantic | pytest | Git | Docker basics  
**AI Tools:** Cursor (primary IDE) | Claude Code (complex tasks) | Kimi K2.5 (free alt)  
**Deploy:** Railway / Render / Fly.io | Vercel (frontend)

---

### Phase 0: Foundations | ~10 days
**Learn:** Git workflow, OOP basics, Error Handling, File I/O, Virtual Envs, HTTP/REST fundamentals  
**SQL Minimum:** SELECT, INSERT, UPDATE, DELETE, JOIN, WHERE — *enough to debug when AI breaks the DB*  
**Approach:** Try yourself first → AI helps when stuck → Review AI code  
**Project:** Weather CLI (API, env vars, error handling)  
**Exit Criteria:** Repo pushed to GitHub; explain code line-by-line; fix one AI bug yourself  
**Sources:**
- [CS50P — Harvard](https://cs50.harvard.edu/python/)
- [Fireship — Git in 100s](https://www.youtube.com/watch?v=hwP7WQkmECE)

---

### Phase 1: Software Dev + Prompt Engineering for Coding | ~3 weeks
**Learn:** FastAPI, Pydantic, pytest, Docker basics  
**Prompt Engineering for Coding:**
- Context Management (what files to feed AI)
- Iterative Refinement (how to evolve a prompt across turns)
- Debug Prompting (how to present errors for best AI fixes)
- Architecture Prompting (how to describe a system so AI designs correctly)
- Code Review Prompts (how to ask AI to audit security/performance/logic)
**AI Tools:** Cursor daily workflow + Claude Code for complex tasks  
**Project:** Task Manager API (FastAPI, SQLite, tests, Dockerfile)  
**Exit Criteria:** Build a new feature end-to-end using only AI prompts; review and fix AI output independently  
**Skip:** Metaclasses, advanced design patterns, deep testing theory  
**Sources:**
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [TestDriven.io — FastAPI](https://testdriven.io/blog/fastapi-crud/)
- [Cursor Academy](https://www.cursor.com/academy)
- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/overview)

---

### Phase 2: Web + LLM APIs | ~2 weeks
**Learn:** HTML/CSS/JS reading level (DOM, fetch, JSON only — no frameworks), LLM APIs (OpenAI/Claude/Kimi), API keys, structured output, function calling basics  
**Project:** Personal Dashboard (FastAPI + simple frontend + AI integration)  
**Exit Criteria:** Working dashboard with AI feature live; understand every API call AI wrote  
**Skip:** CSS Grid deep dive, React/Vue, advanced frontend architecture  
**Sources:**
- [Fireship — Vibe Coding](https://www.youtube.com/@Fireship)
- [OpenAI API Docs](https://platform.openai.com/docs)

---

### Phase 3: Backend + Database + Auth | ~2 weeks
**Learn:** PostgreSQL migration, SQL debugging, JWT Auth basics (enough to secure an API)  
**Project:** Notes App v1 (Full backend, JWT auth, PostgreSQL, deployed)  
**Exit Criteria:** Secure API with auth and DB; debug one SQL query AI wrote wrong; live deploy  
**Skip:** OAuth, Session/Cookies deep dive, DB administration  
**Sources:**
- [Stripe Docs](https://stripe.com/docs) (for later reference)

---

### Phase 4: RAG + Agents | ~3 weeks
**Priority order:**
1. **RAG (1.5 weeks):** Simple semantic search on your own data. Use a library/AI to implement, not from scratch.
2. **AI Agents (1 week):** Lightweight — one agent that breaks a task into steps, not multi-agent orchestration.
3. **MCP Awareness (3-4 days):** Know what it is. Build one simple MCP Server only if your project needs it.
**Project:** AI Notes App v2 (RAG search on notes, simple agent for task breakdown)  
**Exit Criteria:** Deployed app with RAG working; understand how agent decomposes tasks  
**Skip:** Advanced RAG tuning, multi-agent frameworks, complex MCP servers  
**Sources:**
- [Pinecone — RAG from Scratch](https://www.pinecone.io/learn/series/rag/)
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

---

### Phase 5: Real Projects | ~5–6 weeks
**Project 1 — Automation Tool (1 week):** Web scraping or API automation (e.g., price tracker, email automation, data pipeline)  
**Project 2 — SaaS Micro-Tool (3 weeks):** URL Shortener with Analytics OR AI Content Generator. Include auth, dashboard, and **optional** Stripe billing (Stripe can be added later; focus on shipping first).  
**Project 3 — Multi-Agent System with MCP (1–2 weeks):** Research agent + writer agent + reviewer agent using Claude Code + MCP for file/tool access. *This is where MCP is actually used, not in isolation.*  
**Exit Criteria:** 3 GitHub repos with professional README + demo GIF/video; at least 1 app live and usable  
**Skip:** Complex microservices, advanced DevOps  
**Sources:**
- [Stripe Docs](https://stripe.com/docs)
- [IndieHackers](https://www.indiehackers.com/)
- [MCP Documentation](https://modelcontextprotocol.io/introduction) (for P3)

---

### Phase 6: Portfolio & Launch | ~2 weeks
**Learn:** GitHub profile optimization, technical writing, personal landing page, community engagement  
**Project:** Personal landing page showcasing 3 projects + 1 technical blog post  
**Exit Criteria:** Public portfolio live; first paid client or SaaS launch  
**Skip:** Advanced marketing, SEO, ads  
**Sources:**
- [Pieter Levels](https://twitter.com/levelsio)
- [IndieHackers Podcast](https://www.indiehackers.com/podcasts)

---

## Key Principles
1. **AI Coding starts Phase 1** — but Phase 0 is hybrid (you try first, AI helps when stuck)
2. **Prompt Engineering for Coding is a standalone skill** — not just "using Cursor"
3. **SQL minimum is non-negotiable** — enough to debug AI-generated queries
4. **MCP is used in a real project (P3), not learned in isolation** — when you actually need to connect AI to external tools
5. **4 months = projects ready, not "finished learning"** — professionalism comes from continuous building
