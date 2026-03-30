# InboundAIVoice — Complete App Analysis & Production Guide

## 1. Architecture Overview

```mermaid
graph TD
    subgraph "Inbound Call Flow"
        PSTN["📞 PSTN/SIP Caller"] --> VoBiz["VoBiz SIP Gateway"]
        VoBiz --> LK["LiveKit Cloud (WebRTC)"]
    end

    subgraph "Docker Container (supervisord)"
        LK --> Agent["agent.py (LiveKit Worker)"]
        Agent --> STT["Sarvam STT (saaras:v3)"]
        Agent --> LLM["OpenAI GPT-4o-mini"]
        Agent --> TTS["Sarvam TTS (bulbul:v3)"]
        Agent --> Tools["AI Tool Functions"]
        Dashboard["ui_server.py (FastAPI :8000)"]
    end

    subgraph "External Services"
        Tools --> CalCom["Cal.com (Booking API)"]
        Tools --> Telegram["Telegram Bot"]
        Tools --> WhatsApp["Twilio WhatsApp"]
        Agent --> Supabase["Supabase (Postgres + S3/MinIO)"]
        Agent --> Egress["LiveKit Egress → S3 Recording"]
    end

    Dashboard --> Supabase
```

### Two-Process Architecture
The system runs **two processes** managed by `supervisord`:

| Process | File | Port | Role |
|---|---|---|---|
| **Voice Agent Worker** | `agent.py start` | 8081 (LiveKit internal) | Handles all voice calls via LiveKit protocol |
| **Dashboard UI Server** | [ui_server.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/ui_server.py) (uvicorn) | 8000 | FastAPI server serving HTML dashboard + REST APIs |

---

## 2. Complete Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **WebRTC/SIP Gateway** | LiveKit Cloud | Manages real-time audio rooms, SIP-to-WebRTC bridge |
| **SIP Provider** | VoBiz | Connects PSTN phone numbers to LiveKit via SIP |
| **Speech-to-Text** | Sarvam AI `saaras:v3` (primary), Deepgram `nova-2` (optional) | Transcribes caller's speech, supports multilingual auto-detect |
| **LLM / Brain** | OpenAI `gpt-4o-mini` (default), supports Groq, Claude | Generates intelligent responses + tool calls |
| **Text-to-Speech** | Sarvam AI `bulbul:v3` (primary), ElevenLabs (optional) | Converts AI text to speech in 9 Indian languages |
| **Database** | Supabase (self-hosted PostgreSQL) | Stores call_logs, call_transcripts, active_calls |
| **Object Storage** | MinIO (via Supabase self-hosted S3) | Stores call recordings (.ogg) |
| **Booking/Calendar** | Cal.com API v2, Google Calendar API (optional) | Checks availability + creates appointments |
| **Notifications** | Telegram Bot API, Twilio WhatsApp | Real-time alerts on bookings/call completions |
| **Webhooks** | n8n / Custom webhook | CRM integration events |
| **Monitoring** | Sentry (error tracking), Prometheus (metrics) | Production observability |
| **Dashboard** | FastAPI + embedded HTML/JS SPA | Admin panel for config, logs, CRM, analytics |
| **Containerization** | Docker multi-stage, supervisord | Production deployment |

---

## 3. Complete Feature Inventory

### Voice Agent Features
1. **Inbound call handling** — Auto-receives SIP calls via LiveKit + VoBiz
2. **Outbound calling** — Dispatch AI calls to any number via dashboard or CLI ([make_call.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/make_call.py))
3. **Bulk calling** — Call multiple numbers simultaneously from dashboard
4. **Multilingual support** — 9 Indian languages + auto-detect mode (Hindi, English, Tamil, Telugu, Kannada, Malayalam, Marathi, Gujarati, Bengali)
5. **Language presets** — One-click language switching via dashboard
6. **Caller memory** — Loads last call summary from DB for returning callers
7. **Rate limiting** — Max 5 calls/hour per phone number
8. **Turn limits** — Auto-closes after 25 turns (configurable)
9. **Filler word filtering** — Drops echoes and noise words ("okay", "hmm", "haan")
10. **Noise cancellation** — LiveKit BVC plugin (optional)
11. **Call transfer** — Transfer to human agent via SIP
12. **Call end** — AI-triggered hangup via SIP

### Booking & Calendar
13. **Check availability** — Queries Cal.com or Google Calendar for open slots
14. **Book appointments** — Creates Cal.com bookings or Google Calendar events
15. **Cancel bookings** — Cancellation via Cal.com API
16. **Business hours check** — Returns current open/closed status
17. **Same-day filtering** — Shows only future slots for today

### Post-Call Processing
18. **Transcript extraction** — Full conversation saved to DB
19. **Sentiment analysis** — GPT-4o-mini classifies call as positive/neutral/negative/frustrated
20. **Cost estimation** — Computes estimated $/call based on duration + tokens
21. **Call recording** — Records via LiveKit Egress → S3/MinIO (.ogg)
22. **Real-time transcript streaming** — Inserts each utterance into `call_transcripts` table live

### Notifications
23. **Telegram alerts** — Booking confirmed, cancelled, no-booking, agent errors
24. **WhatsApp confirmation** — Sends booking confirmation to caller via Twilio
25. **n8n webhook** — Delivers `call_completed` event to any CRM/automation

### Dashboard Features
26. **Dashboard stats** — Total calls, bookings, avg duration, booking rate
27. **Call logs** — Full history with transcript download
28. **Recording playback** — Links to .ogg audio files
29. **Booking calendar** — Monthly calendar view with booking dots + day detail modal
30. **CRM contacts** — Auto-deduped contact list from call history
31. **Agent settings** — Edit greeting, system prompt, endpointing delay
32. **Model selection** — Switch LLM model (GPT-4o-mini, 4o, 4.1, etc.)
33. **Voice selection** — 10 Sarvam voices + 9 languages
34. **API credentials** — UI to update all API keys at runtime
35. **Outbound calling** — Single and bulk call dispatch from UI
36. **Demo link** — Browser-based demo call via LiveKit JS SDK
37. **Prometheus metrics** — `/metrics` endpoint for monitoring
38. **Health check** — `/health` endpoint for load balancer probes

### Infrastructure
39. **Multi-stage Docker build** — Smaller production images
40. **Supervisord** — Process management for agent + UI
41. **Per-client configs** — Phone-number-specific `configs/{phone}.json`
42. **Sentry integration** — Error tracking with async support

---

## 4. Call Recording Fix (Self-Hosted Supabase + MinIO)

> [!CAUTION]
> Your call recordings are failing because LiveKit Egress cannot reach your self-hosted MinIO endpoint. This is the #1 issue to fix.

### Root Cause Analysis

The recording code in [agent.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/agent.py#L592-L622) uses LiveKit's **Egress service** which runs on **LiveKit Cloud's servers** (not your machine). The egress tries to upload to:

```
SUPABASE_S3_ENDPOINT=https://supabase.trusync.cloud:9000
```

**The problem:**
1. LiveKit Egress runs on LiveKit Cloud infrastructure (not your server)
2. The egress process tries to upload to `supabase.trusync.cloud:9000` (your MinIO)
3. If this endpoint is not **publicly accessible with a valid TLS certificate on port 9000**, the upload fails
4. MinIO's default credentials and self-signed certs are rejected by LiveKit's S3 client

### Fix Steps

#### Step 1: Ensure MinIO is Publicly Accessible on Port 9000
Your MinIO API must be reachable from the internet (LiveKit Cloud needs to reach it):

```bash
# Verify MinIO is accessible from outside
curl -I https://supabase.trusync.cloud:9000
```

If this returns a connection error or certificate error, you need to:
- Expose port 9000 through your reverse proxy (Nginx/Caddy/Traefik)
- Ensure TLS terminates properly (use a valid Let's Encrypt cert, not self-signed)

#### Step 2: Use a Reverse Proxy for MinIO S3 API
Add a path-based route in your reverse proxy. For **Nginx**:

```nginx
# MinIO S3 API (for LiveKit Egress uploads)
server {
    listen 443 ssl;
    server_name s3.trusync.cloud;  # or supabase.trusync.cloud

    ssl_certificate /etc/letsencrypt/live/s3.trusync.cloud/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/s3.trusync.cloud/privkey.pem;

    # Increase body size for audio file uploads
    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

#### Step 3: Create the `call-recordings` Bucket
Log into MinIO Console (usually port 9001) and create a bucket named `call-recordings`.

#### Step 4: Update [.env](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/.env) Endpoint to Use the Proxied URL

```env
# Use the reverse-proxied endpoint (port 443, valid TLS)
SUPABASE_S3_ENDPOINT=https://s3.trusync.cloud
SUPABASE_S3_REGION=local
SUPABASE_S3_ACCESS_KEY=zLoQMPp3MSWQFQWS
SUPABASE_S3_SECRET_KEY=1JobLbHsVtb70E3NV9bEk7vdGaPFcVMt
```

> [!IMPORTANT]
> The endpoint must NOT include the bucket name or any path — just the base S3 URL.

#### Step 5: Fix the Recording URL Construction
In [agent.py line 844-847](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/agent.py#L844-L847), the recording URL is constructed as:
```python
recording_url = (
    f"{os.environ.get('SUPABASE_URL','')}/storage/v1/object/public/"
    f"call-recordings/recordings/{ctx.room.name}.ogg"
)
```
This assumes Supabase's **Storage REST API** which proxies MinIO. For a self-hosted setup, verify the bucket is accessible via the Supabase Storage API by enabling the public access on the bucket, or use a direct MinIO URL:
```python
recording_url = (
    f"{os.environ.get('SUPABASE_S3_ENDPOINT','')}/call-recordings/"
    f"recordings/{ctx.room.name}.ogg"
)
```

#### Step 6: Test the Recording
```bash
# Make a test call and check agent logs for:
# [RECORDING] Started egress: <egress_id>
# [RECORDING] Stopped. URL: <url>

# If you see "[RECORDING] Failed to start recording:" check:
# 1. MinIO is reachable from LiveKit Cloud  
# 2. Bucket "call-recordings" exists
# 3. S3 credentials are correct
# 4. force_path_style=True is set (already done in your code ✅)
```

---

## 5. Production Setup Guide

### 5.1 Database Setup (Supabase Self-Hosted)

Run both SQL migrations in order via the Supabase SQL Editor:

```sql
-- 1. Base table
-- File: supabase_setup.sql (creates call_logs table)

-- 2. Analytics + Real-time tables
-- File: supabase_migration_v2.sql (adds sentiment, cost, transcripts, active_calls)
```

Also add the missing columns for `recording_url` and `caller_name`:
```sql
ALTER TABLE call_logs ADD COLUMN IF NOT EXISTS recording_url TEXT;
ALTER TABLE call_logs ADD COLUMN IF NOT EXISTS caller_name TEXT;
```

### 5.2 Docker Build & Deploy

```bash
# Build
docker build -t inbound-voice-agent .

# Run with environment variables
docker run -d \
  --name voice-agent \
  -p 8000:8000 \
  -p 8081:8081 \
  --env-file .env \
  --restart unless-stopped \
  inbound-voice-agent
```

### 5.3 LiveKit SIP Trunk Setup

1. Go to [LiveKit Cloud Dashboard](https://cloud.livekit.io/)
2. Create an **Inbound SIP Trunk** with your VoBiz numbers
3. Create a **SIP Dispatch Rule** → route to agent `outbound-caller`
4. Run [setup_trunk.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/setup_trunk.py) for outbound trunk configuration

### 5.4 Dashboard Access
- Dashboard URL: `http://your-server:8000/`
- Demo page: `http://your-server:8000/demo`
- Health check: `http://your-server:8000/health`
- Prometheus metrics: `http://your-server:8000/metrics`

> [!WARNING]
> The dashboard has **NO AUTHENTICATION**. For production, add a reverse proxy with basic auth or OAuth.

```nginx
# Example Nginx basic auth
location / {
    auth_basic "Voice Agent Admin";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://localhost:8000;
}
```

---

## 6. Production CPU & Memory Recommendations

### Recommended Server Specs

| Concurrency Level | vCPUs | RAM | Storage | Use Case |
|---|---|---|---|---|
| **1-5 concurrent calls** | 2 vCPU | 4 GB | 40 GB SSD | Development / small business |
| **5-15 concurrent calls** | 4 vCPU | 8 GB | 80 GB SSD | Medium production |
| **15-50 concurrent calls** | 8 vCPU | 16 GB | 160 GB SSD | High-volume production |
| **50+ concurrent calls** | 16 vCPU | 32 GB | 320 GB SSD | Enterprise (with horizontal scaling) |

### Breakdown by Component

| Component | CPU Impact | Memory Impact | Notes |
|---|---|---|---|
| [agent.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/agent.py) (LiveKit Worker) | **High** — audio processing per call | ~200 MB base + ~50 MB/active call | The main bottleneck |
| [ui_server.py](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/ui_server.py) (FastAPI) | **Low** | ~100 MB | Single-worker uvicorn |
| Supabase (self-hosted) | **Medium** | 2-4 GB for PostgreSQL | Separate server recommended for >10 calls |
| MinIO | **Low** | 512 MB | Mainly disk I/O for recordings |
| Silero VAD | **Medium** | ~300 MB for ONNX model | Loaded once per worker |

### Concurrency Architecture

> [!IMPORTANT]
> The current [supervisord.conf](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/supervisord.conf) runs **1 agent worker** and **1 uvicorn worker**. For production concurrency:

**Option A: Vertical Scaling (Simple)**
```ini
# supervisord.conf — increase workers
[program:agent]
command=python agent.py start --num-idle-processes=5
```

**Option B: Horizontal Scaling (Recommended for 20+ calls)**
- Deploy multiple Docker containers behind a load balancer
- LiveKit Cloud automatically distributes calls to available agents
- Each container handles 5-10 concurrent calls
- Use a shared Supabase/PostgreSQL instance

```bash
# Run 3 agent containers
docker compose up --scale voice-agent=3
```

### Key Production Settings

```env
# Raise LiveKit agent concurrency
LIVEKIT_AGENTS_NUM_IDLE_PROCESSES=5

# Sentry for error tracking
SENTRY_DSN=https://your-sentry-dsn@sentry.io/123
ENVIRONMENT=production
```

---

## 7. Cost Optimization — What You Can Replace

Here's an analysis of each paid service and whether you can reduce costs:

### Current Monthly Cost Estimate (for ~500 calls/month, avg 2 min each)

| Service | Cost Estimate | Can Replace? |
|---|---|---|
| **LiveKit Cloud** | $50-100/mo (SFU + Egress) | ⚠️ Partially |
| **OpenAI GPT-4o-mini** | ~$15/mo | ✅ Yes |
| **Sarvam AI (STT+TTS)** | ~$20-40/mo | ⚠️ Partially |
| **VoBiz SIP** | ~$10-30/mo (per DID + minutes) | ❌ Required |
| **Supabase (self-hosted)** | $0 (own server) | ✅ Already free |
| **Cal.com** | $0-15/mo (free tier available) | ✅ Already near-free |
| **Telegram** | $0 | ✅ Free |

### Optimization Recommendations

#### 1. LLM: Replace OpenAI with Groq (FREE tier or very cheap)

Your code already supports Groq! Just change the config:

```json
{
    "llm_provider": "groq",
    "llm_model": "llama-3.3-70b-versatile"
}
```

| | OpenAI GPT-4o-mini | Groq Llama-3.3-70b |
|---|---|---|
| Latency | ~400ms | ~200ms (faster!) |
| Cost | $0.15/1M input tokens | Free tier: 30 req/min |
| Quality | Excellent | Very good for voice tasks |

> [!TIP]
> **Groq is the #1 cost-saver.** It's free for low-to-medium volume AND faster than OpenAI. Your code already supports it via `llm_provider: "groq"`. Just get a free API key from [console.groq.com](https://console.groq.com/).

#### 2. STT: Use Deepgram Instead of Sarvam (if English-heavy)

Your code already supports Deepgram. For English or English-dominant use:

```json
{
    "stt_provider": "deepgram"
}
```

Deepgram `nova-2` is very accurate and cheaper for English. However, **Sarvam is better for Hindi/Indian languages** — so keep Sarvam if your callers speak Hindi/Telugu/Tamil.

> [!NOTE]
> If most of your calls are in **Hinglish/Hindi/Telugu**, stick with Sarvam STT. It's specialized for Indian languages and outperforms Deepgram for these.

#### 3. TTS: Sarvam is the Best Choice for Indian Languages — Keep It
Sarvam's `bulbul:v3` is the best Indian-language TTS available. ElevenLabs is 5-10x more expensive and worse for Indian languages. **No change needed.**

#### 4. LiveKit: Consider Self-Hosting LiveKit for Volume

For 500+ calls/month, self-hosting LiveKit can save significantly:

```bash
# Self-host LiveKit on your server
docker run --rm -p 7880:7880 -p 7881:7881 -p 7882:7882/udp \
    livekit/livekit-server --dev
```

| | LiveKit Cloud | Self-Hosted |
|---|---|---|
| Cost | Usage-based ($0.004/min participant) | $0 (server cost only) |
| Setup | Easy (managed) | Complex (TURN/STUN, TLS, ports) |
| Egress | Built-in | Must deploy livekit-egress container |
| Best for | < 500 calls/mo or quick start | > 500 calls/mo |

> [!WARNING]
> Self-hosting LiveKit requires opening UDP ports, configuring TURN servers, and deploying the Egress service separately. Only do this if you have DevOps capacity.

#### 5. VoBiz SIP: Cannot Replace (Required)
VoBiz provides your phone numbers and PSTN connectivity. This is essential infrastructure. **No alternative unless you switch to Twilio/Exotel** (which cost similar or more).

#### 6. Supabase (Self-Hosted): Already Optimal ✅
You're already self-hosting Supabase — this saves $25-300/mo vs. Supabase Cloud. **Keep this.**

### Recommended Cost-Optimized Stack

```
BEFORE (current):
  OpenAI GPT-4o-mini ........ ~$15/mo
  LiveKit Cloud ............. ~$75/mo
  Sarvam AI ................. ~$30/mo
  VoBiz ..................... ~$20/mo
  Supabase self-hosted ...... ~$0
  ─────────────────────────────────
  Total ..................... ~$140/mo

AFTER (optimized):
  Groq (free tier) .......... $0/mo     ← SAVE $15
  LiveKit Cloud ............. ~$75/mo   (keep for now)
  Sarvam AI ................. ~$30/mo   (keep — best for Indian langs)
  VoBiz ..................... ~$20/mo
  Supabase self-hosted ...... ~$0
  ─────────────────────────────────
  Total ..................... ~$125/mo   (immediate savings)

AGGRESSIVE (self-host LiveKit too):
  Groq (free tier) .......... $0/mo
  LiveKit self-hosted ....... $0/mo     ← SAVE $75
  Sarvam AI ................. ~$30/mo
  VoBiz ..................... ~$20/mo
  Supabase self-hosted ...... ~$0
  ─────────────────────────────────
  Total ..................... ~$50/mo    (maximum savings)
```

---

## 8. Production Checklist

- [ ] **Security**: Add authentication to dashboard (Nginx basic auth or OAuth)
- [ ] **Security**: Move API keys out of [config.json](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/config.json) (it's stored in plaintext on disk)
- [ ] **Security**: Remove credentials from [.env](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/.env) in git (add to [.gitignore](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/.gitignore))
- [ ] **Database**: Run both SQL migrations ([supabase_setup.sql](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/supabase_setup.sql) + [supabase_migration_v2.sql](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/supabase_migration_v2.sql))
- [ ] **Recording**: Fix MinIO S3 accessibility (see Section 4 above)
- [ ] **Recording**: Create `call-recordings` bucket in MinIO
- [ ] **VoBiz**: Fill in actual SIP credentials in [.env](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/.env) (currently placeholders)
- [ ] **Transfer**: Set actual `DEFAULT_TRANSFER_NUMBER` in [.env](file:///c:/Users/admin/Downloads/InboundAIVoice-main/InboundAIVoice-main/.env)
- [ ] **Monitoring**: Configure Sentry DSN for error tracking
- [ ] **Scaling**: Increase `--num-idle-processes` for concurrency
- [ ] **TLS**: Ensure all endpoints use valid TLS certificates
- [ ] **Backup**: Set up PostgreSQL backups for call_logs data
- [ ] **Cost**: Switch LLM to Groq for immediate savings
- [ ] **DNS**: Point a domain to your server for the dashboard
