# PDF-to-Podcast Agent (ASI:One + AgentChatProtocol + AgentPaymentProtocol)

A multi-agent system that:

- Accepts a **PDF research paper** via the **AgentChatProtocol**
- Converts it into a **2-host debate podcast** (MP3 + DOCX transcript) using **ASI:One** for scripting and **OpenAI TTS** for voices
- Offers **live Q&A** with paper-aware host agents (free)
- Runs a **turn-by-turn live debate** between hosts, gated by a **$10 Stripe payment** via the **AgentPaymentProtocol**
- Supports **16 host personality combos** (e.g. Investigative Journalist vs Futurist)

Built on the [Fetch.ai uAgents](https://github.com/fetchai/uAgents) framework for the [ASI:One Innovation Lab](https://innovationlab.fetch.ai).

## Features

- ✅ PDF text extraction with pdfplumber
- ✅ RAG-style key insight extraction (core thesis, metrics, controversy)
- ✅ AI-generated debate script between a Skeptic and an Expert
- ✅ Parallel TTS voice synthesis with pydub audio stitching
- ✅ DOCX transcript with extended director's cut
- ✅ Live Q&A — tag @skeptic-agent or @expert-agent to ask anything
- ✅ Live Debate — 8-turn agent-to-agent debate streamed in chat
- ✅ Host Personality Customization — 16 combos across 4 presets
- ✅ Stripe payment gate ($10 Live Show Pass) via AgentPaymentProtocol
- ✅ Docker Compose deployment for all 6 agents

## How it works

```text
User uploads PDF to ASI:One
        │
        ▼
  ┌─────────────┐    ExtractRequest     ┌──────────────┐
  │ Orchestrator │──────────────────────▶│ RAG Extractor│
  │  (port 8000) │◀─ ResearchInsights ──│  (port 8001) │
  │              │                      └──────────────┘
  │              │    PodcastScript      ┌──────────────┐
  │              │──────────────────────▶│ Scriptwriter │
  │              │◀─ PodcastScript ─────│  (port 8002) │
  │              │                      └──────────────┘
  │              │    PodcastScript      ┌──────────────┐
  │              │──────────────────────▶│ Voice Studio │
  │              │◀─ AudioResponse ─────│  (port 8003) │
  │              │                      └──────────────┘
  │              │    ContextInjection   ┌──────────────┐
  │              │─────────────────────▶│ Host A       │
  │              │    DebateTurn         │ "Skeptic"    │
  │              │─────────────────────▶│  (port 8004) │
  │              │                      └──────────────┘
  │              │    ContextInjection   ┌──────────────┐
  │              │─────────────────────▶│ Host B       │
  │              │    DebateTurn         │ "Expert"     │
  │              │─────────────────────▶│  (port 8005) │
  └─────────────┘                      └──────────────┘
```

1. **Orchestrator** extracts text from the PDF with `pdfplumber`
2. **RAG Extractor** distills 40+ pages into 3 structured facts (JSON mode)
3. **Scriptwriter** turns facts into 10–14 lines of natural debate banter
4. **Voice Studio** fires parallel TTS calls and stitches a single MP3
5. **Orchestrator** generates a DOCX transcript and delivers everything to the user
6. **Host A & Host B** remain available for live Q&A and debate rounds

## Payment flow

1. User types **"debate"** or **"customize"** in chat
2. Orchestrator sends `RequestPayment` with embedded Stripe Checkout (`ui_mode="embedded_page"`)
3. User completes payment in the Stripe overlay
4. ASI:One sends `CommitPayment` → Orchestrator verifies via Stripe API → sends `CompletePayment`
5. Features unlock — user types **"continue debate"** to start the live show

## Getting keys

### ASI:One

- Create an API key from the [ASI:One developer page](https://asi1.ai)
- Set it as `ASI1_API_KEY`

### OpenAI (TTS only)

- Get an API key from [platform.openai.com](https://platform.openai.com)
- Set it as `OPENAI_API_KEY`
- Used only for text-to-speech audio generation — all text generation uses ASI:One

### Agentverse

- Get an API key from [agentverse.ai](https://agentverse.ai)
- Set it as `AGENTVERSE_API_KEY`

### Stripe (test mode — optional)

- Use a Stripe sandbox for testing (no real money moves). See [Stripe Sandboxes](https://docs.stripe.com/sandboxes).
- Get your test keys. See [Stripe API keys](https://docs.stripe.com/keys).
- Copy:
  - **Secret key** (`sk_test_...`) → `STRIPE_SECRET_KEY`
  - **Publishable key** (`pk_test_...`) → `STRIPE_PUBLISHABLE_KEY`
- Leave `STRIPE_SECRET_KEY` blank to disable payment gating (free/dev mode).

## Prerequisites

- Python 3.10+
- ffmpeg on PATH (`winget install ffmpeg` · `brew install ffmpeg` · `apt install ffmpeg`)
- Docker (optional, for containerised deployment)

## Setup

```bash
# Clone the repo
git clone https://github.com/stripathy1999/PDF-Podcast-Agent.git
cd PDF-Podcast-Agent

# Create virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
# .\venv\Scripts\Activate.ps1  # Windows

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Print agent addresses and paste into .env
python get_addresses.py
```

## Running locally (6 terminals)

```bash
# Terminal 1–5: start sub-agents first
python extractor_agent.py
python scriptwriter_agent.py
python voice_studio_agent.py
python host_a_agent.py
python host_b_agent.py

# Terminal 6: start orchestrator last
python orchestrator.py
```

Or use the convenience launcher (starts all 6 as subprocesses):

```bash
python run.py
```

## Running with Docker

```bash
cp .env.example .env
# Edit .env with your API keys and agent addresses

docker-compose up --build -d
docker-compose logs -f
```

## Connecting to ASI:One

1. Start the Orchestrator — it prints an **Agent inspector** link:
   ```
   Agent inspector available at https://agentverse.ai/inspect/?uri=...
   ```
2. Open the inspector link and click **Connect** → **Mailbox** → **Finish**
3. Go to [asi1.ai](https://asi1.ai) and find `pdf_podcast_orchestrator` by name or address

## Testing

### Via ASI:One

1. Open [ASI:One](https://asi1.ai)
2. Start a chat with the agent
3. Upload a PDF and type: **"Turn this into a 3-minute debate"**
4. The agent replies with the podcast MP3, DOCX transcript, and script preview
5. Tag **@skeptic-agent** or **@expert-agent** to ask follow-up questions (free)
6. Type **"debate"** to unlock the live show via Stripe ($10)

### Local smoke test (no ASI:One)

```bash
python test_pipeline.py "path/to/paper.pdf"
```

## Project structure

```text
PDF-Podcast-Agent/
├── orchestrator.py        # Main agent — chat protocol, payment, debate relay
├── extractor_agent.py     # Agent 1: RAG extraction (port 8001)
├── scriptwriter_agent.py  # Agent 2: Debate script generation (port 8002)
├── voice_studio_agent.py  # Agent 3: TTS + audio stitching (port 8003)
├── host_a_agent.py        # Host A: The Skeptic — Q&A + debate (port 8004)
├── host_b_agent.py        # Host B: The Expert — Q&A + debate (port 8005)
├── schemas.py             # Pydantic models (typed contracts between agents)
├── get_addresses.py       # Prints agent addresses (run first)
├── run.py                 # Convenience launcher (all 6 agents)
├── test_pipeline.py       # Local smoke test
├── requirements.txt       # Python dependencies
├── .env.example           # Template for environment variables
├── Dockerfile             # Container image (Python 3.12 + ffmpeg)
├── docker-compose.yml     # Multi-service deployment (6 containers)
├── render.yaml            # Render.com deployment config
└── output/                # Generated MP3/DOCX files (gitignored)
```

## Notes

- The **orchestrator** is the only public-facing agent. The five sub-agents never appear in ASI:One's discovery index.
- State is stored in `ctx.storage` per session — each podcast gets a unique `session_id`.
- The **live debate** accumulates all turns internally and delivers the full transcript in one message at the end to avoid repetition in chat.
- Host agents receive the full paper context via `ContextInjection` so they can answer any question about the document.
- `audioop-lts` in `requirements.txt` is only installed on Python 3.13+ (pydub compatibility shim).

## Troubleshooting

- **"Missing ASI1_API_KEY / OPENAI_API_KEY / AGENTVERSE_API_KEY"**
  - Make sure you copied `.env.example` → `.env` and filled in the values.
- **"I do not have enough funds to register on Almanac contract"**
  - Safe to ignore for local dev. The agent still runs via mailbox + Agentverse.
- **Port already in use (WinError 10048)**
  - Kill the stale process: `Get-NetTCPConnection -LocalPort 8000 | Select-Object OwningProcess` then `Stop-Process -Id <pid> -Force`
- **"Endpoint configuration overrides mailbox setting"**
  - The orchestrator removes its explicit `endpoint` when `AGENTVERSE_API_KEY` is set. Make sure the key is present in `.env`.
- **Debate hosts repeat arguments**
  - Full debate history is passed to each host via the `debate_history` field. Prompts explicitly instruct hosts to avoid repetition.
- **Docker build fails with audioop-lts**
  - The `requirements.txt` uses a Python version marker so `audioop-lts` is skipped on Python <3.13. Rebuild with `docker-compose build --no-cache`.

## Resources

- [Innovation Lab Docs](https://innovationlab.fetch.ai/resources/docs/intro)
- [Agentverse](https://agentverse.ai/)
- [ASI:One API](https://asi1.ai/)
- [uAgents Framework](https://github.com/fetchai/uAgents)
- [Agent Chat Protocol](https://innovationlab.fetch.ai/resources/docs/agent-creation/uagent-creation)
- [Agent Payment Protocol](https://innovationlab.fetch.ai/resources/docs/payments)
- [Stripe Sandboxes](https://docs.stripe.com/sandboxes)
