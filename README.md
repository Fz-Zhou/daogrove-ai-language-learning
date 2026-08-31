# Daogrove — AI Mandarin Speaking Practice

Daogrove is a voice-first Mandarin practice product for travelers preparing for real situations in China. A learner chooses a scenario—or describes their own—then speaks with an AI role-player in beginner-paced Mandarin.

The interface adds Chinese, pinyin, English meaning, survival vocabulary, and phrase coaching without turning the role-play into a translation lesson.

**Live product:** [Open Daogrove →](https://daogrove.com)

> [!IMPORTANT]
> This is a public, documentation-only portfolio case study. The production application and source code remain private. This repository contains no credentials, customer data, real business metrics, private prompts, webhook definitions, or deployment configuration.

![Daogrove landing page with an ink-wash bamboo interface](screenshots/landing.png)

## The problem

Recognizing a phrase and retrieving it during a live conversation are different skills.

A traveler may remember `我想办理入住` (“I'd like to check in”) but freeze when a receptionist asks an unexpected follow-up. Phrase books and flashcards help with recognition; they do not reproduce turn-taking, listening pressure, or a conversation that changes direction.

Daogrove explores a focused product hypothesis:

> Short, situation-specific voice rehearsals can help beginner travelers become more comfortable responding when a real conversation stops following the script.

This is a product hypothesis, not a claim of measured learning efficacy.

## Product approach

The practice loop is intentionally narrow:

1. Choose a travel scenario or describe a custom situation.
2. Preview the AI's role, the learner's goal, and a useful opening phrase.
3. Speak with an AI character using push-to-talk voice interaction.
4. Follow live transcript cards with Chinese, pinyin, English, and highlighted keywords.
5. Recover from one realistic complication rather than reciting a fixed dialogue.
6. Review useful phrases, the path taken, and what to try next.

The product includes authored entry scenarios for predictable quality, pre-generated common scenarios for fast startup, and schema-validated generation for long-tail requests.

## Product screens

These are direct captures of the implemented Daogrove interface using the public, authored hotel pressure-test flow. They contain no learner account, private conversation, payment record, production URL, or production analytic.

### Scenario setup

![Daogrove hotel check-in scenario setup](screenshots/scenario-entry.png)

The setup page makes the role-play contract explicit before the microphone starts: the situation, AI role, learner goal, and opening phrase are visible in one place.

### Live conversation support

![Daogrove live hotel conversation interface](screenshots/conversation.png)

The live page keeps the spoken exchange primary while supplying the current transcript, a phrase to use, task guidance, microphone state, and survival vocabulary. The screenshot shows the implemented interface—not a separately designed portfolio mockup.

## System overview

![Sanitized Daogrove system architecture](diagrams/system-architecture.png)

The key architectural decision is a secure, low-latency realtime path:

1. The browser asks a Next.js server route to start practice.
2. The server verifies identity, limits, entitlement, and the trusted scenario.
3. The server uses the long-lived provider credential to mint a short-lived, single-use Live token locked to the approved model and session configuration.
4. The browser receives only session-scoped connection material, then streams native audio directly to Gemini Live.
5. Optional captions and coaching run asynchronously, so they cannot block the spoken exchange.

The full design is documented in [System architecture](docs/architecture.md). AI-specific contracts, validation, caching, and approval boundaries are covered in [AI workflows](docs/ai-workflows.md).

## Engineering highlights

### Secure realtime sessions

- Long-lived model credentials never enter application source or browser code.
- Token minting happens only after server-side authorization and scenario resolution.
- Each Live credential is single-use, time-limited, and constrained to the intended configuration.
- Unexpected drops use a fresh token and a bounded reconnect path while preserving the logical practice session.

### Browser audio pipeline

- Web Audio and MediaDevices handle microphone capture, PCM conversion, push-to-talk, and streamed playback.
- Audio contexts are prepared during the learner's interaction to avoid browser autoplay deadlocks.
- Partial transcripts, playback state, permission errors, cleanup, and reconnection have explicit UI states.
- The application server does not proxy or create its own archive of the realtime audio stream.

### Structured AI generation

- Custom scenarios use schema-constrained JSON rather than free-form lesson text.
- Runtime validation checks required fields, practice steps, phrase structure, and keyword references.
- Authored, pre-generated, cached, and newly generated content share one typed domain model.
- Content-derived caches reduce repeated generation, translation, and coaching work.

### Product and operational boundaries

- Clerk identity and server-side entitlement checks protect cost-bearing actions.
- Stripe webhooks update subscription state; the browser is never trusted as the billing source of truth.
- First-party events describe the activation funnel without requiring IP-address storage.
- Private n8n workflows support feedback routing, reliability, and planning; publishing, outreach, deployment, and spend remain human-approved actions.

## Technology snapshot

| Area | Technology | Responsibility |
| --- | --- | --- |
| Web application | Next.js 15, React 19, TypeScript | App Router UI, server routes, typed state and contracts |
| Interface | Tailwind CSS, GSAP | Responsive ink-wash visual system and reduced-motion-aware interaction |
| Realtime AI | Google Gemini Live | Native audio role-play, turn detection, and transcription |
| Text AI | Gemini structured generation | Scenarios, captions, target phrases, and expression coaching |
| Browser media | Web Audio API, MediaDevices | Capture, PCM conversion, playback scheduling, and cleanup |
| Identity | Clerk | Authentication and account-scoped authorization |
| State and cache | Upstash Redis | Caches, limits, practice usage, subscription mappings, and private records |
| Billing | Stripe | Hosted checkout, billing portal, and signed webhooks |
| Analytics | First-party events, Vercel Analytics | Activation and product-learning signals |
| Automation | n8n | Private, approval-gated operational workflows |
| Hosting | Vercel | Next.js application and server-route deployment |

Technology choices reflect the private implementation at the time this case study was prepared and may evolve.

## Project scope demonstrated

- Product framing and interaction design
- Realtime browser audio and multimodal AI integration
- Full-stack TypeScript architecture
- Structured LLM output, validation, caching, and graceful degradation
- Authentication, subscription, and usage enforcement
- Reliability and reconnect behavior
- Product instrumentation and feedback loops
- Human-controlled AI operations

See [Product design](docs/product-design.md) for the user, learning loop, design principles, and tradeoffs. A fully fictional end-to-end example is available in [Learning workflow](examples/learning-workflow.md).

## Repository contents

```text
daogrove-ai-language-learning/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── ai-workflows.md
│   └── product-design.md
├── diagrams/
│   └── system-architecture.png
├── screenshots/
│   ├── landing.png
│   ├── scenario-entry.png
│   └── conversation.png
└── examples/
    └── learning-workflow.md
```

This repository is not a runnable distribution of the product.

## Current limitations

- Realtime quality depends on the browser, microphone, network, and model behavior.
- Schema validation catches malformed output but cannot guarantee that every generated phrase is pedagogically ideal.
- Phrase coaching suggests more natural wording; it is not a formal tone or pronunciation score.
- The current product focuses on individual practice sessions rather than a complete Mandarin curriculum.
- Detailed long-term learning history and proficiency modeling are not yet part of the core learner experience.
- No learning-outcome study, production performance figures, or business results are presented here.

## Public-repository safety boundary

Intentionally excluded:

- application source, Git history, build artifacts, and deployment files;
- API keys, signing secrets, access tokens, and environment values;
- private account identifiers, infrastructure IDs, webhook details, and non-public service endpoints;
- learner, customer, message, billing, feedback, or operational records;
- real dashboards, traffic, conversion, revenue, or reliability figures;
- internal system prompts, agent prompts, tool payloads, and private workflow definitions.

The screenshots are direct captures of the implemented public interface using an authored demo scenario. Any example transcripts or illustrative values elsewhere in this case study are fictional or synthetic.
