# Muhammad Aqib

Software engineer in Lahore working on real-time voice AI, telephony audio pipelines, and backend systems.

Open to Voice AI and software engineering roles (remote).  
[aqibnawab.top](https://www.aqibnawab.top) · [Resume](https://www.aqibnawab.top/resume) · [Writing](https://www.aqibnawab.top/blogs) · [X](https://x.com/1Muhammad_AQIB) · [LinkedIn](https://www.linkedin.com/in/m-aqib-nawab/) · [Email](mailto:aqibnawab1100@gmail.com)

## Voice AI work

### [voice-eval-toolkit](https://github.com/AQIB-NAWAB/voice-eval-toolkit) (`qsv`)
Black-box CLI that measures what a caller actually hears on a call: how fast the agent goes quiet when interrupted, false interruptions, turn gaps, and concurrent load over LiveKit or local loopback. Exports JSON, Markdown, self-contained HTML traces, and OpenTelemetry spans (Langfuse / Phoenix).  
[Repo](https://github.com/AQIB-NAWAB/voice-eval-toolkit) · [Landing page](https://voice-eval-toolkit.vercel.app) · [Explainer](https://www.aqibnawab.top/projects/voice-eval-toolkit)

<img src="./assets/bargein-timeline.png" alt="Loopback call timeline showing caller interruption and 200 ms agent stop latency from qsv bargein" width="100%" />

### [telephony-wer-bench](https://github.com/AQIB-NAWAB/telephony-wer-bench) (`twb`)
Streaming speech-to-text benchmark for real phone audio. Applies seeded telephony impairments (8 kHz G.711 mu-law/A-law, Opus, Gilbert-Elliott burst packet loss, acoustic echo, jitter, background noise), streams 20 ms frames in real time, and reports WER, latency, and partial transcript stability.  
[Repo](https://github.com/AQIB-NAWAB/telephony-wer-bench) · [Landing page](https://telephony-wer-bench.vercel.app) · [Explainer](https://www.aqibnawab.top/projects/telephony-wer-bench)

<img src="./assets/wer-by-condition.png" alt="Streaming WER by telephony condition for Vosk and faster-whisper over 40 LibriSpeech utterances" width="100%" />

### [QuickStart AI](https://github.com/AQIB-NAWAB/Quickstart-AI)
Open-source multi-tenant voice and chat agent platform (in development). Connects SIP and LiveKit calling, streaming STT/LLM/TTS, custom tools, staff inbox handoff, and outbound campaigns across 7 separate backend services.  
[Repo](https://github.com/AQIB-NAWAB/Quickstart-AI) · [Live](https://quickstartai.site/) · [Explainer](https://www.aqibnawab.top/projects/quickstart-ai)

## Voice AI talk & notes

- [From Phone Call to AI Conversation (YouTube talk)](https://youtu.be/sviflxmcdhM?si=A1rstadfVIMFBgJG): WebRTC handshakes, jitter buffers, barge-in scoring, and phone-line STT benchmarks.
- [How OpenAI Made Voice AI Feel Like a Real Conversation: 8 Engineering Changes](https://www.aqibnawab.top/blogs/openai-voice-ai-engineering)
- [Voice Jitter Buffer: The Hardest Part of Building AI Voice Agents](https://www.aqibnawab.top/blogs/voice-jitter-buffer)
- [WebRTC: Real-Time Communication on the Web](https://www.aqibnawab.top/blogs/webrtc)
- [Two people saved the same agent. One change vanished.](https://www.aqibnawab.top/blogs/two-people-saved-the-same-agent)
- [We Stopped Installing LLM SDKs in Every Microservice](https://www.aqibnawab.top/blogs/outbound-services-resilience)

## Stack

- **Voice & real-time:** LiveKit (rooms, agents, SIP), WebRTC, RTP / jitter buffers, Twilio, Telnyx, OpenAI Realtime API, Deepgram, Whisper, Vosk, ElevenLabs, Cartesia, VAD, 8 kHz G.711 DSP.
- **Backend & infra:** TypeScript, Node.js, NestJS, Python, FastAPI, PostgreSQL, pgvector, Redis, BullMQ, Kafka, Docker, Kubernetes, AWS, OpenTelemetry.
- **Frontend & mobile:** React, Next.js, React Native, Kotlin (Android), Electron.

## Other shipped work & open source

- **[Edorax](https://www.edorax.com/)** (Founder, Aug 2026 to present): hands-on engineering learning platform across Next.js, Express/PostgreSQL, and Electron (30 published courses, 277 enrollments, 21 browser visual labs, 46 Docker/Linux shell labs).
- **RideNear** (Software Engineer, Jul 2025 to Aug 2026): backend and full-stack work on a multi-tenant transport platform with 45-permission RBAC, feature flags, an MCP AI agent over Firebase and AWS RDS, and a localized CMS.
- **[P&L App](https://pnlapp.co/)** (Lead Developer, Jan 2024 to Feb 2026): React Native trading journal with 50,000+ Google Play downloads, 20+ brokerages synced via SnapTrade, and a native Kotlin Discipline Mode using Android Accessibility APIs.
- **[B0Bot](https://github.com/c2siorg/b0bot)** (GSoC 2026, C2SI): split a Flask monolith into API, ingestion, and notification services with PostgreSQL/pgvector, Redis, and BullMQ. [Final report](https://github.com/c2siorg/GSoC/blob/master/GSoC-2026/07-Muhammad-Aqib-B0Bot.md).
- **[Expensify/App](https://github.com/Expensify/App/pull/65201)** ($500 bounty) · **[JSON Schema](https://github.com/search?q=author%3AAQIB-NAWAB+org%3Ajson-schema-org+is%3Apr+is%3Amerged&type=pullrequests)** (13+ merged PRs) · **Dental Strivers LMS** (220 lessons, HLS video, voice assistant) · **Dev Weekends** (mentor).
