# Day 5: LLM Provider Decision

## Decision
**Primary LLM:** Google Gemini (Flash / Flash-Lite)
**Fallback / upgrade path:** Claude Sonnet, OpenAI GPT-4o
**Offline/local option:** Ollama (Llama 3) — planned for later integration

## Why Gemini as primary
- **Genuinely free tier** with generous daily request limits (1,500 requests/day on
  Flash) and no credit card required — removes cost as a concern entirely for a
  student/hackathon project with no budget.
- **Confirmed working** — successfully integrated and tested on Day 6 using the current
  `google-genai` SDK and `gemini-flash-latest` model, returning accurate, well-reasoned
  plain-English security analysis (e.g. correctly explained SMB port 445 exposure risk).
- Solid LangChain support (`langchain-google-genai`) if we adopt LangChain as our
  provider-abstraction layer later.
- 1M token context window on Flash models — comfortably covers our planned inputs
  (Nmap output, Event Logs, and eventually pcap/log files).

## Trade-offs we're accepting
- Flash-tier models are less capable than Claude Sonnet or GPT-4o on complex multi-step
  reasoning and tool-calling chains — worth monitoring as we build the
  scan → summarize → flag risk → remediate pipeline in later weeks.
- Free-tier prompts may be used by Google for model training, unlike paid-tier usage —
  a consideration if SentinelAI ever processes genuinely sensitive real-world scan data.
  Something to revisit before any production/public use beyond development.
- Google has a fast model deprecation cycle (we already hit one retired model name
  during Day 6 testing) — we're using the `gemini-flash-latest` alias specifically to
  reduce how often this breaks our code.

## Why Claude Sonnet / GPT-4o are kept as documented fallbacks, not primary
- Both are strong, arguably more capable options — Claude Sonnet in particular has a
  larger context window (200K) and stronger multi-step tool-calling reliability.
- Both cost money per token (no meaningful free tier for production use), which isn't
  justified for our current development stage when Gemini's free tier already meets
  our needs.
- Kept as an easy upgrade path: if Gemini's accuracy proves insufficient for MITRE/OWASP
  mapping (something we'll formally benchmark around Day 31-37), we can switch with
  minimal code change if our LLM access is built behind a provider-agnostic interface.

## Architecture decision
LLM access is abstracted behind a provider-agnostic interface so any provider can be
swapped via a config flag (`--llm gemini`, `--llm claude`, `--llm openai`). Multi-LLM
support (all 4 providers, including local Ollama) is scheduled for Days 31-44 per the
100-day roadmap. Benchmarking to confirm Gemini's mapping accuracy meets our 90%+
target happens in Week 5 (Days 31-37) before we commit to Gemini long-term for the
final product.

## Status
✅ Decision finalized — Day 5 complete
✅ First live connection proven — Gemini API, Day 6
⬜ Formal accuracy benchmark vs. Claude/GPT-4o — scheduled Day 31-37