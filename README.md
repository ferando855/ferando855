### Hey, I'm Fernando 👋

I'm an **Applied AI Engineer & Tech Lead** from Chile 🇨🇱. I build production AI systems that help people search government records, make sense of legal documents and get through paperwork.

I spend my days shipping products, building document intelligence pipelines, training and evaluating local LLMs on my Mac Studio, and occasionally convincing small models to do surprisingly difficult things.

I like figuring out which parts of a problem an LLM can handle and which ones deserve a few lines of deterministic code. If a model cites a law, I want to check the article. If it reads a table, I want to check the math.

---

### Things I've shipped (and keep poking at)

- **[VotoVisible](https://www.votovisible.cl)** — Chilean legislative activity, speeches & votes made searchable with RAG and traceable source citations *(~2.5k visits/mo)*
- **[BuscaTuRemate](https://www.buscaturemate.cl)** — Scraping & LLM extraction turning scattered judicial, insolvency & private auction notices into clean listings *(~1.8k visits/mo)*
- **[InsolvIA](https://www.insolvia.cl)** — Insolvency bulletin monitor: PDFs + table geometry + local LLMs + deterministic math checks *(never trust an LLM to add numbers)*
- **[ClaroEstado](https://www.claroestado.cl)** — Chilean public procurement intelligence & AI-assisted tender prioritization

---

### Open source & research

- **[Chilean Legal Eval](https://github.com/ferando855/chilean-legal-eval)** — Does giving a model the text of the law change its answers? I published 3,360 local LLM evaluations and built a citation verifier, a corpus of 9,608 articles across 21 Chilean statutes and an 839-item judicial benchmark.
- **[ChileKit](https://github.com/ferando855/chilekit)** — A TypeScript library, CLI and MCP server for calculating Chilean payroll, taxes and legal deadlines. People and AI agents can run the same checks.
- **[Cadencia-CL](https://github.com/GHAnalytics-cl/cadencia-cl)** — I fine-tuned Qwen3.5-9B on Apple Silicon with SFT and DPO, then compared it with an editorial guide for writing natural Chilean Spanish.
- **[Estrado-CL](https://github.com/GHAnalytics-cl/estrado-cl)** — How well can a 0.8B model explain what a Chilean court decided? A LoRA experiment with a published error analysis.

---

### My stack & daily AI crew

| Layer | What I actually use |
|---|---|
| **Languages** | `Python` · `TypeScript` · `SQL` · `PL/pgSQL` · `R` · `Rust` |
| **Web** | `Next.js` · `React` · `Node.js` · `Tailwind CSS` · `Zod` |
| **Data** | `PostgreSQL` · `Supabase` · `pgvector` · `Redis` · `pandas` |
| **AI & Agents** | `OpenAI` · `Anthropic` · `Vercel AI SDK` · `MCP` · `RAG` · `Structured Outputs` |
| **Local Inference & Training** | `oMLX` · `MLX` · `LoRA` · `SFT` · `DPO` · `LLM Evals` |
| **Document Intelligence** | `OCR` · `Tesseract` · `PyMuPDF` · `pdfplumber` · `Playwright` |
| **Cloudflare** | `Workers` · `Durable Objects` · `Containers` · `OpenNext` |
| **Infrastructure & CI** | `Vercel` · `Docker` · `GitHub Actions` |
| **Integrations** | `Resend` · `Mercado Pago` |
| **Testing & Observability** | `Vitest` · `pytest` · `Sentry` · `PostHog` |
| **Daily AI Crew** | **Opus 5.5** · **Astra 6.3** · **4 Neon** |

---

### Side quests

- Running local-first inference on Apple Silicon (`oMLX`) with cloud fallbacks when local models get confused
- Multi-agent AI research experiments (mostly trying to falsify our own hypotheses before celebrating)
- Occasional bug hunting on **HackerOne**
- Won an **OpenAI** technical activation by hunting down a Codex easter egg

---

📫 **Say hi:** [ghanalytics.cl/work](https://ghanalytics.cl/work) · [LinkedIn](https://www.linkedin.com/in/fernando-garcia-huidobro-hechetle/) · [X](https://x.com/fernandooghh) · `fgarcia-huidobroh@ghanalytics.cl`
