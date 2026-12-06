<div align="center">
  <a href="https://www.aqibnawab.top" target="_blank">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/voice-hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/voice-hero-light.svg" />
      <img alt="Muhammad Aqib — Voice AI &amp; Real-Time Systems Engineer" src="./assets/voice-hero-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://www.aqibnawab.top"><strong>aqibnawab.top</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.aqibnawab.top/resume"><strong>Resume (Web &amp; PDF)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/sviflxmcdhM?si=A1rstadfVIMFBgJG"><strong>Voice AI Tech Talk</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.aqibnawab.top/blogs"><strong>Writing</strong></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/1Muhammad_AQIB"><strong>X</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/m-aqib-nawab/"><strong>LinkedIn</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:aqibnawab1100@gmail.com"><strong>Email</strong></a>
</p>

---

### Voice AI Systems & Benchmarks

Most voice agent dashboards only report server-side LLM/TTS spans. They stay blind to what the caller actually hears on a real phone line: **8 kHz G.711 degradation**, **RTP jitter**, **late barge-in cutoffs**, and **false interruptions**. I build open-source voice agent platforms, audio evaluation harnesses, and streaming STT benchmarks to measure and fix those layers directly.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/voice-bench-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/voice-bench-light.svg" />
    <img alt="Voice AI Benchmarks and Systems — telephony-wer-bench, voice-eval-toolkit, QuickStart AI" src="./assets/voice-bench-dark.svg" width="100%" />
  </picture>
</div>

<br />

<table>
  <tr>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/AQIB-NAWAB/voice-eval-toolkit">voice-eval-toolkit</a></strong><br />
      <code>qsv · CLI</code><br /><br />
      Black-box audio evaluation harness for voice agents. Sends scripted caller audio with controlled interruptions over LiveKit or loopback, scores stop latency, false cutoffs, turn gaps, and exports traces to OpenTelemetry (Langfuse / Phoenix).<br /><br />
      <a href="https://github.com/AQIB-NAWAB/voice-eval-toolkit">Repo</a> · <a href="https://voice-eval-toolkit.vercel.app">Site</a> · <a href="https://www.aqibnawab.top/projects/voice-eval-toolkit">Explainer</a>
    </td>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/AQIB-NAWAB/telephony-wer-bench">telephony-wer-bench</a></strong><br />
      <code>twb · STT Bench</code><br /><br />
      Reproducible streaming STT benchmark under real phone-line effects: 8 kHz G.711 μ-law encoding, packet loss, jitter, and background noise. Streams 20 ms frames and reports WER, finalization latency, and partial transcript churn.<br /><br />
      <a href="https://github.com/AQIB-NAWAB/telephony-wer-bench">Repo</a> · <a href="https://telephony-wer-bench.vercel.app">Site</a> · <a href="https://www.aqibnawab.top/projects/telephony-wer-bench">Explainer</a>
    </td>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/AQIB-NAWAB/Quickstart-AI">QuickStart AI</a></strong><br />
      <code>Open-Source Platform</code><br /><br />
      Multi-tenant AI agent platform bringing inbound/outbound SIP &amp; LiveKit voice calls, streaming STT/LLM/TTS, website chat, custom tools, staff handoff, and lead research together across 7 isolated backend services.<br /><br />
      <a href="https://github.com/AQIB-NAWAB/Quickstart-AI">Repo</a> · <a href="https://quickstartai.site/">Live</a> · <a href="https://www.aqibnawab.top/projects/quickstart-ai">Explainer</a>
    </td>
  </tr>
</table>

---

### Voice AI Writing & Talk

- **YouTube Tech Talk — [From Phone Call to AI Conversation](https://youtu.be/sviflxmcdhM?si=A1rstadfVIMFBgJG)**  
  End-to-end production architecture for real-time voice agents: WebRTC handshakes, RTP jitter buffers, barge-in evaluation, and telephony STT benchmarks.
- **[How OpenAI Made Voice AI Feel Like a Real Conversation: 8 Engineering Changes](https://www.aqibnawab.top/blogs/openai-voice-ai-engineering)**  
  Faster WebRTC handshakes, full-duplex models, turn-taking, and background reasoning with interactive diagrams.
- **[Voice Jitter Buffer: The Hardest Part of Building AI Voice Agents](https://www.aqibnawab.top/blogs/voice-jitter-buffer)** *(with animated walkthrough)*  
  Why UDP wins over TCP, RTP sequence numbers and timestamps, and how 20–40 ms jitter buffers protect real-time latency budgets.
- **[WebRTC: Real-Time Communication on the Web](https://www.aqibnawab.top/blogs/webrtc)** *(with animated walkthrough)*  
  Signaling, NAT traversal, STUN/TURN relays, ICE candidates, and SFU vs MCU scaling.
- **[Two people saved the same agent. One change vanished.](https://www.aqibnawab.top/blogs/two-people-saved-the-same-agent)**  
  Protecting live voice agent calls with frozen published snapshots, optimistic versioning, and atomic pointers in PostgreSQL.
- **[We Stopped Installing LLM SDKs in Every Microservice](https://www.aqibnawab.top/blogs/outbound-services-resilience)**  
  Centralizing streaming model calls, retries, keys, and per-tenant spend policies behind internal gateway services.

---

### Voice AI & Systems Stack

| Layer | Tools & Protocols |
| :--- | :--- |
| **Telephony & Transport** | WebRTC, LiveKit (Rooms, Agents, SIP), Twilio, Telnyx, RTP / Jitter Buffers, STUN / TURN |
| **Speech & Turn-Taking** | OpenAI Realtime API, Deepgram, Whisper, Vosk, ElevenLabs, Cartesia, VAD, Barge-In, 8 kHz G.711 DSP |
| **Agent Runtime & Evals** | LangGraph, LangChain, MCP, RAG, pgvector, OpenTelemetry (Langfuse / Phoenix), Barge-In & WER Harnesses |
| **Production Backend** | TypeScript, Node.js, NestJS, Python, FastAPI, PostgreSQL, Redis, BullMQ, Kafka, Docker, Kubernetes, AWS |

---

### Production Software & Open Source

Beyond Voice AI tooling, I ship production full-stack, mobile, and desktop software end to end:

- **[Edorax](https://www.edorax.com/)** (`Founder · Aug 2026 – Present`) — Live hands-on learning platform across Next.js, Express + PostgreSQL, and Electron with **30 published courses**, **277 enrollments** across 89 users, **21 browser visual labs**, and **46 Linux/Docker shell labs**.
- **RideNear** (`Software Engineer · Jul 2025 – Aug 2026`) — Rebuilt B2B/B2C multi-tenant platforms with 45-permission RBAC, feature flags, an MCP AI agent over Firebase & AWS RDS, and a localized CMS.
- **[P&L App](https://pnlapp.co/)** (`Lead Developer · Jan 2024 – Feb 2026`) — Cross-platform React Native trading journal with **50,000+ Google Play downloads**, 20+ brokerage sync via SnapTrade, and a native Kotlin *Discipline Mode*.
- **Open Source & Community** — [Google Summer of Code '26 with C2SI (B0Bot)](https://summerofcode.withgoogle.com/programs/2026/projects/7sf7V0bk) ([Final report](https://github.com/c2siorg/GSoC/blob/master/GSoC-2026/07-Muhammad-Aqib-B0Bot.md)) · [Expensify/App #65201](https://github.com/Expensify/App/pull/65201) ($500 bounty) · [JSON Schema](https://github.com/search?q=author%3AAQIB-NAWAB+org%3Ajson-schema-org+is%3Apr+is%3Amerged&type=pullrequests) (13+ merged PRs) · Dev Weekends Mentor.

---

<p align="center">
  <sub>
    Open to <strong>Voice AI &amp; Software Engineering</strong> roles · <a href="https://www.aqibnawab.top">aqibnawab.top</a> · <a href="https://www.aqibnawab.top/resume">Resume</a> · <a href="mailto:aqibnawab1100@gmail.com">aqibnawab1100@gmail.com</a>
  </sub>
</p>
