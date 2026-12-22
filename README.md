# Agentforce Speech App

> A voice interface for Salesforce Agentforce agents. I use it in customer meetings.

> **Before deployment** — This is a single-user demo. Anyone who can reach the API can access
> shared conversations and use the configured Salesforce connection. Put the entire site, including
> `/api`, behind private access restricted to the intended operator. Use synthetic data and a
> least-privileged demo org. Salesforce OAuth authenticates the server to Salesforce and does
> not sign visitors in to this app.
>
> The audio player sends speech text in the query string of GET requests to `/api/tts`.
> Omit query strings and request bodies from proxy, hosting and monitoring logs. Check
> the platform’s own access logs before using real data. Browsers can cache audio for
> an hour, so use a private browser profile on a trusted device.

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](http://sfdc.co/CGEon)

---

## Why I built this

Agentforce lets users ask questions of their CRM and update it in natural language. This app adds voice: you speak to your agent and it answers out loud, hands-free, on any device. A field rep can log notes after a customer visit without touching a keyboard. A support agent can pull case history mid-call by asking for it. A manager can check pipeline status on the way to a meeting.

The underlying Agentforce agent handles the business logic. This app puts a voice front end on it, as a PWA that installs on iPhone and Android.

I built it for my own use across enterprise deals in manufacturing, retail, automotive, energy, and consumer goods. I open-sourced it after seeing teammates spend hours building their own versions. With the one-click Heroku deploy, an SE can have a working demo in under an hour without using the command line.

---

| Ready | Listening | Thinking |
|---|---|---|
| ![Ready state: tap the mic to start](docs/screenshot-ready.png) | ![Listening state: live waveform, tap to send](docs/screenshot-listening.png) | ![Thinking state: agent processing](docs/screenshot-thinking.png) |

---

## What it does

- **Voice-first conversation** with any Salesforce Agentforce Service Agent via the Agentforce API
- **Streaming responses with early TTS**: SSE streaming begins playing the first complete sentence via TTS before the full response arrives, reducing perceived latency
- **Agent Transparency Panel**: a real-time sidebar showing per-request pipeline timing (STT, agent processing, session creation), Salesforce session IDs, message type breakdowns, and expandable raw API responses; designed for technical reviews and demos
- **Speech quality**: ElevenLabs Scribe v1 for transcription, ElevenLabs Allison for natural TTS, via Salesforce Speech Foundations API
- **Animated visual feedback**: state-driven ripple effects (blue recording → yellow thinking → green speaking) so the audience can follow along in demos
- **PWA**: installs on iPhone and Android as a native app; no App Store required
- **Conversation history**: PostgreSQL-backed session persistence across interactions
- **Voice-only mode**: hands-free operation for field demos and accessibility use cases
- **One-click deploy**: full Heroku deployment via web UI, no CLI required

---

## Architecture

```
Client (React 18 + TypeScript + Vite)
    ├── PWA shell (service worker, manifest, offline UI)
    ├── Voice recording (MediaRecorder — WebM/Opus, M4A fallback for iOS Safari)
    ├── SSE streaming consumer with early TTS latency optimization
    ├── Agent Transparency Panel (per-request observability)
    ├── Animated UI (Tailwind + shadcn/ui)
    └── Server state via React Query; routing via wouter (2KB)

Server (Node.js + Express + TypeScript)
    ├── Salesforce Agentforce API client
    │     └── SSE streaming endpoint with JSON fallback + conversation expiry recovery
    ├── Salesforce Speech Foundations API proxy (STT + TTS)
    ├── Two independent OAuth2 client-credentials connections
    │     └── In-memory token caching with 25-min expiry
    └── IStorage interface → MemStorage (default) or PostgreSQL (swap-in)

Database (PostgreSQL via Drizzle ORM)
    ├── Conversation sessions
    └── Message turns (user + agent, with Salesforce message IDs)

Tests (Vitest)
    └── Agentforce client, storage layer, transparency pipeline
```

**Tech stack:** TypeScript · React 18 · Node.js · Express · PostgreSQL · Drizzle ORM · Salesforce Agentforce API · Salesforce Speech Foundations · ElevenLabs · Heroku

---

## SE Guide

For more on architecture, data flow, agent types, customization, demo talking points, customer Q&A, troubleshooting, and development setup, see [`SE_GUIDE.md`](./SE_GUIDE.md).

---

## Setup

You'll need:
- A Salesforce org with Einstein and Agentforce enabled
- An active Agentforce Service Agent
- A Heroku account ([Salesforce employees: sign up here](https://basecamp.salesforce.com/content/techforce-heroku-for-sfdc-employees))

**Total setup time: ~30–45 minutes**

### Credentials you'll gather

| Variable | Source |
|---|---|
| `SALESFORCE_DOMAIN_URL` | Setup → My Domain |
| `SALESFORCE_CONSUMER_KEY` | Connected App → Consumer Details |
| `SALESFORCE_CONSUMER_SECRET` | Connected App → Consumer Details |
| `SALESFORCE_AGENT_ID` | Agent Builder URL (`0Xx...`) |
| `SALESFORCE_SPEECH_DOMAIN_URL` | Same as Domain URL |
| `SALESFORCE_SPEECH_CONSUMER_KEY` | External Client App → Consumer Details |
| `SALESFORCE_SPEECH_CONSUMER_SECRET` | External Client App → Consumer Details |

> Full step-by-step walkthrough below. Every step uses the Salesforce and Heroku web interfaces, with no terminal required.

---

## Part 1: Salesforce org setup

### Enable Einstein

1. Setup → search **Einstein Setup**
2. Toggle **Turn on Einstein** → refresh the page

### Enable Agentforce

1. Setup → search **Agentforce Agents**
2. Click **Turn on Agentforce** → refresh the page

### Create an Agentforce Service Agent

> This app is designed for **Agentforce Service Agent**. It has not been tested with Employee Agent.

1. Setup → **Agentforce Agents** → **New Agent** → **Service Agent**
2. Add name, description, topics, instructions, and data sources
3. **Save** → **Activate** → **Deploy**
4. Open the agent and copy the Agent ID from the URL (the string after the last `/`, starts with `0Xx`)
5. Save as `SALESFORCE_AGENT_ID`

### Get your domain URL

1. Setup → **My Domain**
2. Copy your full domain URL (e.g. `https://your-domain.my.salesforce.com`)
3. Save as both `SALESFORCE_DOMAIN_URL` and `SALESFORCE_SPEECH_DOMAIN_URL`

---

## Part 2: Connected app for the Agentforce API

### Create the app

1. Setup → **External Client Apps** → **Settings**
2. Enable **Allow access to External Client App consumer secrets via REST API**
3. Enable **Allow Creation of Connected Apps**
4. Click **New External Client App**
5. Fill in name and contact email

### Configure OAuth

- **Callback URL:** `https://login.salesforce.com`
- **Scopes to add:**
  - Access chatbot services (`chatbot_api`)
  - Access the Salesforce API Platform (`sfap_api`)
  - Manage user data via APIs (`api`)
  - Perform requests at any time (`refresh_token, offline_access`)
- **Uncheck:** Require PKCE, Require Secret for Web Server Flow, Require Secret for Refresh Token Flow
- **Check:** Enable Client Credentials Flow, Issue JWT-based access tokens

### Configure policies

1. From the app → **Manage** → **Edit Policies**
2. **Permitted Users:** Admin approved users are pre-authorized
3. **Client Credentials Flow → Run As:** Select a system integration user
4. Save

### Get credentials

1. Setup → App Manager → find your app → **View** → **Manage Consumer Details**
2. Verify identity, then copy:
   - Consumer Key → save as `SALESFORCE_CONSUMER_KEY`
   - Consumer Secret → save as `SALESFORCE_CONSUMER_SECRET`

### Connect the app to your agent

1. Setup → **Agentforce Agents** → your agent → **Open in Builder**
2. **Connections** tab → turn on updated connections experience
3. **Messaging** connection → **External Apps** → **Add External App**
4. Select **API** connection type → choose your Connected App → Save

> Without this step, all API calls will fail with auth errors.

### Grant user access

1. Setup → **Permission Sets** → **New**
2. Name it (e.g. "Agentforce Voice Connect App Permissions") → Save
3. **Assigned Connected Apps** → **Edit** → add your Connected App → Save
4. **Manage Assignments** → **Add Assignment** → select your integration user → Assign

---

## Part 3: External client app for the Speech Foundations API

### Create the app

1. Setup → **External Client App Manager** → **New**
2. Name it, add your email, keep **Distribution State: Local**

### Configure OAuth

- **Callback URL:** `https://login.salesforce.com`
- **Scopes:** `sfap_api`, `api`, `refresh_token, offline_access`
- **Check:** Enable Client Credentials Flow, Issue JWT-based access tokens
- **Uncheck:** Require PKCE

### Configure policies

1. Edit the app → **OAuth Policies** → **Client Credentials Flow**
2. Enable, set **Run As** to your integration user
3. Enable JWT-based access tokens → Save

### Get credentials

1. External Client App Manager → your app → **Settings** → **OAuth Settings** → **Consumer Key and Secret**
2. Copy:
   - Consumer Key → save as `SALESFORCE_SPEECH_CONSUMER_KEY`
   - Consumer Secret → save as `SALESFORCE_SPEECH_CONSUMER_SECRET`

---

## Part 4: Deploy to Heroku

### Click deploy

Click the **Deploy to Heroku** button at the top of this README.

### Configure

1. Choose an app name and region
2. Fill in all environment variables from your credentials checklist above

> Both domain URLs must include `https://`, e.g. `https://your-domain.my.salesforce.com`

### Deploy

Click **Deploy app** → build takes 2–3 minutes. PostgreSQL provisions automatically.

**If the database doesn't provision automatically:**
1. App dashboard → **Resources** → search `postgres` → add **Heroku Postgres Essential-0** ($5/mo)
2. App dashboard → **More** → **Run console** → run `npm run db:push`

### Verify

1. **Open app** from the Heroku dashboard
2. Grant microphone permissions
3. Press and hold the mic button, speak a question, release
4. You should see: blue (processing) → yellow (thinking) → green (speaking) → audio response

---

## Managing your deployment

All management tasks work from the Heroku web dashboard at [dashboard.heroku.com](https://dashboard.heroku.com).

| Task | Where |
|---|---|
| View/edit env variables | Settings → Config Vars → Reveal Config Vars |
| View live logs | More → View logs |
| Restart app | More → Restart all dynos |
| Run DB migrations | More → Run console → `npm run db:push` |

---

## Troubleshooting

**"Failed to parse URL"**: Your domain URL is missing `https://`. Fix in Settings → Config Vars.

**401 Unauthorized**: Verify Consumer Key/Secret are correct. Wait 2–10 minutes after creating or modifying Connected Apps for propagation. Confirm Client Credentials Flow is enabled and the Connected App is linked to your agent (Part 2).

**"Agent not found"**: Verify the Agent ID, confirm the agent is activated and deployed, and confirm the Connected App is added to the agent under Connections.

**Microphone doesn't work**: Grant permissions in your browser. Must be on HTTPS (Heroku provides this). On iOS, tap rather than hold to trigger the permission dialog first.

**No audio**: Check browser audio permissions, device volume, and iOS mute switch.

---

## Deploy another instance

Click **Deploy to Heroku** again. Each deployment is fully independent with its own database. To demo a different agent, deploy a new instance and change only `SALESFORCE_AGENT_ID`.

---

## Contributing

See [`SE_GUIDE.md`](./SE_GUIDE.md) for development setup, project structure, and contribution guidelines. Issues and PRs welcome.

