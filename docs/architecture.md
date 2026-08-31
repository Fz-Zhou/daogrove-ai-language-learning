# System architecture

Daogrove is a voice-first Mandarin practice product for travelers. The architecture balances four competing needs: low-latency audio, controlled AI behavior, predictable product state, and protection of credentials and private data.

This document describes the portfolio-safe architecture. Production values, operational thresholds, private instructions, account identifiers, and deployment details are intentionally omitted.

![Daogrove system architecture](../diagrams/system-architecture.png)

## Design priorities

1. Keep long-lived provider credentials on the server.
2. Keep the realtime audio path short without creating an application-owned audio archive.
3. Convert generated language content into validated application data.
4. Keep optional AI enrichment outside the critical voice path.
5. Use deterministic code for identity, limits, billing, state, and approvals.

## Technology map

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Experience | Next.js, React, TypeScript | Routing, practice state, typed API boundaries, transcript and review UI |
| Visual system | Tailwind CSS, GSAP | Responsive layout, ink-wash styling, animation, reduced-motion behavior |
| Browser audio | Web Audio API, MediaDevices | Microphone capture, PCM conversion, playback, cleanup, and reconnect support |
| Realtime model | Gemini Live | Native-audio role-play, turn detection, and input/output transcription |
| Text models | Gemini structured generation | Scenario creation, captions, phrase generation, and coaching |
| Identity | Clerk | Sign-in context and server-side authorization |
| Durable state | Upstash Redis | Content caches, rate limits, usage state, subscription mappings, and private records |
| Billing | Stripe | Hosted subscription flow, billing portal, and signed webhooks |
| Delivery | Vercel | Next.js application and server-route hosting |
| Operations | n8n | Private feedback, maintenance, planning, and insight workflows |

## Application layers

### 1. Experience layer

The learner-facing application uses React components in the Next.js App Router. Its primary responsibilities are:

- scenario discovery and custom-intent entry;
- scenario preview, AI role, learner goal, and opening phrase;
- push-to-talk practice controls;
- partial and completed transcript cards;
- Chinese, pinyin, English, and survival keywords;
- target-phrase and natural-expression support;
- task coverage, controlled complications, and post-practice review; and
- explicit states for connection, microphone, recovery, and failure.

React owns the current session state: transcript entries, covered tasks, the active complication, audio status, target phrase, connection mode, and review data. This state is deliberately independent from optional text-model calls so the interface can remain responsive if enrichment is slow or unavailable.

### 2. Trusted application layer

Next.js Route Handlers form the trust boundary between the browser and managed services. They:

- verify identity and origin where appropriate;
- validate request shape, allowed fields, and size;
- apply independent rate and usage limits;
- resolve scenarios from a server-controlled source of truth;
- authorize practice and mint constrained Live credentials;
- run structured text-generation workflows;
- persist feedback before optional downstream automation; and
- verify and process subscription webhooks.

Long-lived Gemini, Stripe, Clerk, email, Redis, and workflow credentials are supplied only through server-side environment configuration. They are neither committed to source nor returned to the browser.

### 3. Realtime voice layer

The spoken exchange uses a direct browser-to-Gemini Live connection authorized by a short-lived, single-use token.

#### Session start

1. The learner starts a selected scenario.
2. The browser requests a Live session from the Next.js backend.
3. The backend checks identity or the bounded guest path, account limits, and practice entitlement.
4. The backend resolves the scenario again instead of trusting client-supplied role instructions.
5. It assembles the runtime configuration and creates a one-use token locked to the approved model, instruction, audio modality, transcription settings, turn detection, and session lifetime.
6. The browser receives the ephemeral token and the exact session-scoped connection configuration required by the Live SDK.
7. The browser captures microphone audio and connects directly to Gemini Live.

The public scenario-preview response contains display data, not the private runtime instruction field. The session route remains the authority that builds the actual Live configuration. Exact production instructions are intentionally not included in this case study.

#### Browser audio pipeline

The client prepares its input and output audio contexts while the learner's click still counts as a user gesture. This avoids a common autoplay failure: the first AI audio arrives, but the browser keeps output suspended because activation expired during network setup.

During practice, the browser:

- captures microphone input with echo cancellation and noise suppression;
- converts floating-point audio samples to the PCM format expected by the model;
- sends audio only while push-to-talk is active;
- decodes returned audio chunks and schedules them on a playback timeline;
- renders partial transcripts before committing stable transcript cards;
- reports explicit listening, thinking, speaking, and reconnecting states; and
- stops tracks, closes contexts, cancels pending work, and releases playback resources on exit.

The application backend does not proxy or store the raw realtime audio stream. Provider-side processing remains subject to the deployment configuration and provider terms.

#### Recovery

A one-use credential cannot be reused after a dropped connection. The recovery flow therefore:

1. invalidates the failed connection;
2. waits with bounded backoff;
3. requests a fresh constrained credential;
4. reconnects while reusing valid microphone and audio contexts; and
5. preserves the logical practice identifier so a reconnect does not count as a separate learner session.

Retries are capped. Permission denial, deliberate stop, expired access, or exhausted recovery becomes a clear user-facing state instead of an infinite loop.

### 4. Structured language-services layer

Text generation is divided into small, independently limited workflows:

- scenario generation;
- improvised-line pinyin and English captions;
- “help me say this” target phrases; and
- natural-expression coaching.

Each workflow requests structured JSON, parses it on the server, validates required fields, and normalizes it before the result becomes UI state. The same call is not allowed to control authentication, billing, or application permissions.

Optional captions and coaching are asynchronous:

- Chinese appears as soon as the Live transcript is available.
- Pinyin and English are patched into the existing card if enrichment succeeds.
- A coaching card is shown only when a valid, useful recommendation exists.
- A failed enrichment request never stops the voice conversation.

### 5. Scenario and cache layer

Runtime scenarios share one typed domain model regardless of source. A resolver can use:

1. a hand-authored scenario for a controlled first experience;
2. a reviewed, pre-generated snapshot for a known scenario;
3. a Redis-cached custom scenario; or
4. a newly generated and validated scenario.

Custom intents use normalized, content-derived identifiers. Repeated translation, phrase, and coaching inputs use content-addressed caches as well. Cache versions can be advanced when a contract or generation policy changes.

This hybrid model provides predictable entry quality without restricting learners to a fixed library.

### 6. Identity, usage, and billing layer

Clerk supplies account identity to server routes. Public discovery stays open, while cost-bearing actions are authorized at the route that performs them.

Practice access is enforced on the server:

- free access is tracked by logical practice identifiers;
- subscription state is read from durable storage;
- member usage is reported during and after practice; and
- reported duration is clamped against wall-clock time rather than trusted directly from the browser.

Stripe owns checkout and the customer portal. Signed webhook events update the application's subscription mapping. Access-sensitive writes are designed to fail safely; webhook processing should fail rather than acknowledge an event before durable state is recorded.

### 7. Product-learning and operations layer

First-party events describe the activation path from landing page to scenario entry, practice start, microphone permission, first spoken turn, completion, and feedback. The event design focuses on product behavior and does not require IP-address storage.

Private n8n workflows sit outside the learner's latency-sensitive path. They can support:

- feedback routing;
- read-only reliability checks;
- maintenance and release triage;
- growth planning; and
- periodic product-insight drafts.

The default automation boundary is analysis and drafting. Publishing, code changes, deployment, learner outreach, billing exceptions, and spend require explicit human approval and separately scoped execution.

## Main runtime flows

### Scenario preparation

```text
Learner intent
    → Next.js scenario route
    → authentication + rate limit
    → authored / pre-generated / cached lookup
    → structured generation when needed
    → runtime validation
    → display-safe scenario response
```

The client receives only the fields needed to render and practise the scenario. The server remains responsible for building the Live-session configuration.

### Live practice

```text
Browser
    → session authorization route
    → identity + entitlement + trusted scenario
    → single-use constrained token
    → browser-to-Gemini Live native audio
    → partial/final transcripts + streamed audio
    → asynchronous captions and coaching
    → local review state
```

### Feedback and operations

```text
Feedback submission
    → validation + abuse control
    → durable record first
    → classification / owner notification
    → best-effort workflow handoff
```

If email or automation is unavailable, the original feedback record remains available to the private owner interface.

## Security and privacy controls

- Long-lived credentials remain in server-side environment configuration.
- Live tokens are one-use, short-lived, and locked to the intended session configuration.
- The server resolves trusted scenario content instead of accepting a browser-authored instruction.
- Requests are field-restricted, size-limited, and type-checked.
- Expensive workflows use separate rate-limit buckets.
- Stripe webhook signatures are verified against the raw request body.
- Owner surfaces require authenticated, allowlisted access and are excluded from search indexing.
- Raw microphone audio is not added to application storage.
- Public assets use scripted or synthetic content only.
- AI guidance is not represented as a certified language or pronunciation assessment.

## Reliability and degradation

| Failure | Behavior |
| --- | --- |
| Known scenario requested | Prefer an authored or pre-generated snapshot |
| Generated scenario is malformed | Reject invalid structure, retry within a small budget, then return a controlled error |
| Translation enrichment fails | Keep the original Chinese transcript visible |
| Coaching fails | Remove the optional pending card and continue practice |
| Live connection drops | Mint a fresh token and attempt a capped reconnect |
| Browser audio is unavailable | Show a microphone- or device-specific recovery path |
| Durable state is unavailable | Fail safely for production access- or billing-sensitive operations |
| Billing persistence fails | Return a retryable webhook failure |
| Email or n8n is unavailable | Keep the saved feedback and skip the optional downstream action |

## Current constraints

- Browser audio behavior varies by device, autoplay policy, and microphone permission.
- Open-ended generated Mandarin still requires sampling, feedback, and language-quality review.
- Expression coaching is advisory and does not constitute an objective pronunciation score.
- The current review is session-local rather than a complete long-term learner history.
- Model and SDK behavior can change, so configuration compatibility must be reverified during upgrades.
