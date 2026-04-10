# PDF-to-Podcast Agent

> Turn any research PDF into a playable 2-host debate podcast with live Q&A and interactive debates — right inside ASI:One.
> Built on the Fetch.ai uAgents framework for the ASI:One Innovation Lab.

---

## What This Agent Does

Reading dense research papers causes serious fatigue. This agent converts any
technical PDF into an MP3 debate podcast featuring two AI hosts, then lets you
interact with the hosts live in the ASI:One chat.

**Core Pipeline:**
1. Upload a PDF → agent extracts key insights via RAG
2. Generates a debate script between a Skeptic and an Expert
3. Synthesises audio with distinct voices using OpenAI TTS
4. Delivers the MP3, a DOCX transcript, and a script preview

**Post-Show Features (Live Show Pass — $10 via Stripe):**
- **Live Debate** — Watch @skeptic-agent and @expert-agent debate the paper turn-by-turn
- **Host Personality Customization** — 16 personality combos (e.g. Investigative Journalist vs Futurist)
- **Extended Q&A** — Tag either host to ask follow-up questions

**Free Features:**
- **Live Q&A** — Tag @skeptic-agent or @expert-agent to ask anything about the paper

---

## Architecture

```
ASI:One Chat
     |  (Agent Chat Protocol + Agent Payment Protocol)
     v
+----------------------------------------------------------+
|          Orchestrator  (port 8000)                        |
|  - PDF text extraction (pdfplumber)                      |
|  - Pipeline dispatch (send_and_receive)                  |
|  - Stripe payment gate (embedded checkout)               |
|  - Live debate orchestration                             |
|  - DOCX generation + audio file serving                  |
+--------+-----------------+--------------+--------+-------+
         |                 |              |        |
  ExtractRequest    ResearchInsights  PodcastScript |
         v                 v              v        |
+----------------+  +-------------+  +-----------+ |
|  RAG Extractor |  | Scriptwriter|  | Voice     | |
|  (port 8001)   |  | (port 8002) |  | Studio    | |
|  ASI:One LLM   |  | ASI:One LLM|  | (port 8003| |
|  JSON mode     |  | -> 10-14    |  | OpenAI TTS| |
|  -> 3 facts    |  | lines       |  | pydub     | |
+----------------+  +-------------+  +-----------+ |
                                                    |
                              ContextInjection / DebateTurn
                              v                     v
                     +----------------+  +----------------+
                     | Host A (Skeptic|  | Host B (Expert)|
                     | (port 8004)    |  | (port 8005)    |
                     | ASI:One LLM    |  | ASI:One LLM    |
                     | Q&A + Debate   |  | Q&A + Debate   |
                     +----------------+  +----------------+
```

---

## Prerequisites

| Tool | Install |
|------|---------|
| Python 3.10+ | [python.org](https://python.org) |
| ffmpeg | `winget install ffmpeg` · `brew install ffmpeg` · `apt install ffmpeg` |
| Docker (optional) | [docker.com](https://docker.com) |
| ASI:One API key | [asi1.ai](https://asi1.ai) |
| OpenAI API key | [platform.openai.com](https://platform.openai.com) (TTS only) |
| Agentverse API key | [agentverse.ai](https://agentverse.ai) |
| Stripe API keys (optional) | [dashboard.stripe.com](https://dashboard.stripe.com/apikeys) |

---

## Setup (Local)

```bash
cd pdf-podcast-agent

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
# .\venv\Scripts\Activate.ps1  # Windows

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Get agent addresses and paste into .env
python get_addresses.py
```

### Running (6 terminals)

```bash
python extractor_agent.py       # Terminal 1
python scriptwriter_agent.py    # Terminal 2
python voice_studio_agent.py    # Terminal 3
python host_a_agent.py          # Terminal 4
python host_b_agent.py          # Terminal 5
python orchestrator.py          # Terminal 6 (start last)
```

Or use the convenience launcher:

```bash
python run.py
```

---

## Setup (Docker)

```bash
cd pdf-podcast-agent

# Configure environment
cp .env.example .env
# Edit .env with your API keys and agent addresses

# Build and start all 6 agents
docker-compose up --build -d

# Check logs
docker-compose logs -f

# Verify all containers are running
docker ps
```

### Docker Commands

```bash
# Stop all agents
docker-compose down

# Rebuild from scratch
docker-compose build --no-cache

# Restart
docker-compose up -d

# View logs for a specific agent
docker-compose logs -f orchestrator
docker-compose logs -f host-a
```

---

## Connecting to ASI:One

1. With the Orchestrator running, copy the Inspector URL from its startup log:
   ```
   Agent inspector available at https://agentverse.ai/inspect/?uri=...
   ```
2. Open that URL in your browser
3. Click **Connect** → **Mailbox** → **Finish**
4. Go to [asi1.ai](https://asi1.ai) and find the agent by name
   `pdf_podcast_orchestrator` or by its address

---

## How to Use

### Generate a Podcast

Upload a PDF to the agent in ASI:One chat, or paste the full text with a prompt:

```
[paste paper text or attach PDF]
Turn this into a 3-minute debate.
```

### Live Q&A (Free)

After the podcast is generated, tag the hosts directly:

```
@skeptic-agent why did you question the sample size?
@expert-agent what evidence supports your claim?
```

### Live Debate ($10 via Stripe)

Type `debate` to trigger the Stripe payment overlay. After payment:

```
continue debate          — start the live debate
customize                — see personality options
A:2 B:3                  — set personalities (e.g. Investigative Journalist + Futurist)
```

### Personality Presets

| # | @skeptic-agent | @expert-agent |
|---|----------------|---------------|
| 1 | Classic Skeptic | Researcher |
| 2 | Investigative Journalist | Industry Insider |
| 3 | Academic Critic | Futurist |
| 4 | Industry Veteran | Enthusiastic Teacher |

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `ASI1_API_KEY` | — | **Required** — ASI:One LLM |
| `OPENAI_API_KEY` | — | **Required** — OpenAI TTS |
| `AGENTVERSE_API_KEY` | — | **Required** — agent mailbox |
| `EXTRACTOR_ADDRESS` | — | From `get_addresses.py` |
| `SCRIPTWRITER_ADDRESS` | — | From `get_addresses.py` |
| `VOICE_STUDIO_ADDRESS` | — | From `get_addresses.py` |
| `HOST_A_ADDRESS` | — | From `get_addresses.py` |
| `HOST_B_ADDRESS` | — | From `get_addresses.py` |
| `ASI1_MODEL` | `asi1-mini` | ASI:One text generation model |
| `TTS_MODEL` | `tts-1` | `tts-1` (fast) or `tts-1-hd` |
| `VOICE_HOST_A` | `alloy` | Voice for the Skeptic |
| `VOICE_HOST_B` | `echo` | Voice for the Expert |
| `SILENCE_MS` | `400` | Gap between dialogue lines (ms) |
| `OUTPUT_DIR` | `output` | Where MP3/DOCX files are saved |
| `STRIPE_SECRET_KEY` | — | Enables payment gate |
| `STRIPE_PUBLISHABLE_KEY` | — | For embedded checkout |
| `STRIPE_LIVE_SHOW_PRICE_CENTS` | `1000` | Price in cents ($10) |

---

## Project Structure

```
pdf-podcast-agent/
├── orchestrator.py        # Main agent — chat protocol, payment, debate relay
├── extractor_agent.py     # Agent 1: RAG extraction (port 8001)
├── scriptwriter_agent.py  # Agent 2: Debate script generation (port 8002)
├── voice_studio_agent.py  # Agent 3: TTS + audio stitching (port 8003)
├── host_a_agent.py        # Host A: The Skeptic — Q&A + debate (port 8004)
├── host_b_agent.py        # Host B: The Expert — Q&A + debate (port 8005)
├── schemas.py             # Pydantic models (typed contracts between agents)
├── get_addresses.py       # Prints agent addresses (run first)
├── run.py                 # Convenience launcher (starts all agents)
├── test_pipeline.py       # Local smoke test
├── requirements.txt       # Python dependencies
├── .env.example           # Template for environment variables
├── Dockerfile             # Container image (Python 3.12 + ffmpeg)
├── docker-compose.yml     # Multi-service deployment (6 agents)
├── .dockerignore
├── .gitignore
├── render.yaml            # Render.com deployment config
└── output/                # Generated MP3/DOCX files
```

---

## Local Test (no ASI:One needed)

```bash
python test_pipeline.py "path/to/paper.pdf"
```
