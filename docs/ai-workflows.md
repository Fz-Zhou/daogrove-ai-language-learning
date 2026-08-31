# AI workflows

Daogrove separates realtime conversation from text-generation support. The Live model handles spoken role-play; smaller structured workflows prepare scenarios, caption improvised lines, generate target phrases, and suggest more natural wording.

This separation keeps each model call narrow, testable, cacheable, rate-limited, and replaceable. Exact production prompts, model credentials, private tool definitions, and operational payloads are intentionally omitted.

## Workflow map

| Workflow | Trigger | Model job | Application guardrails |
| --- | --- | --- | --- |
| Scenario generation | New custom travel intent | Produce a runnable practice structure | Schema, runtime validation, retry budget, cache |
| Realtime role-play | Authorized practice start | Play the other person in the scene | Trusted scenario, locked session configuration, short beginner turns |
| Transcript enrichment | Live AI improvises a line | Add pinyin and English | Async, content cache, failure does not block voice |
| Expression coaching | Learner completes a Mandarin turn | Suggest more natural wording | Preserve intent, short explanation, no pronunciation claim |
| “Help me say it” | Learner describes an intent | Produce one usable target phrase | Required language fields, scenario context, cache |
| Operational assistance | Saved feedback or owner request | Analyze, classify, summarize, or draft | Read-only by default, external actions require approval |

## Design principles

### Use models only where variation is useful

Authentication, authorization, request validation, rate limiting, billing, subscription state, cache selection, usage enforcement, and approval policy remain deterministic application logic.

AI is used for language tasks where flexible output creates value:

- adapting a scenario to a learner's situation;
- responding naturally inside a role-play;
- captioning an improvised Mandarin line;
- suggesting a clearer learner phrase; and
- preparing an internal analysis or draft.

### Treat generated output as untrusted input

A successful model response is not automatically valid application state. Text workflows return schema-constrained JSON, then server code parses, validates, normalizes, and filters it.

Representative, sanitized domain shape:

```ts
type Scenario = {
  id: string;
  title: string;
  goal: string;
  keywords: Array<{
    id: string;
    chinese: string;
    pinyin: string;
    english: string;
  }>;
  steps: Array<{
    title: string;
    staffPhrase: Phrase;
    learnerPhrase: Phrase;
    intentHints: string[];
  }>;
  complications: Array<{
    title: string;
    learnerFacingDescription: string;
  }>;
};
```

This illustrates the public contract, not the private implementation or prompt.

### Keep enrichment off the critical path

The learner should be able to hear and answer the AI without waiting for a caption or coach request.

- Chinese transcript text appears first.
- Pinyin and English can be added later.
- A coach card is optional and removable.
- Failure in an enrichment workflow does not terminate practice.

### Cache by normalized content

Repeated language requests use normalized or content-derived keys. This reduces cost and latency for repeated custom scenarios, improvised lines, target phrases, and coaching requests. Cache versions can change when the output contract or generation policy changes.

### Preserve a human decision boundary

Learner-facing practice can run automatically because its consequence is limited to a private rehearsal. Operational automation may produce classifications, checklists, summaries, and drafts. It does not independently publish, deploy, contact a user, make a billing exception, or spend money.

## 1. Scenario generation

### Input

The scenario builder accepts either metadata for a known travel moment or a short free-text description of what the learner wants to practise.

Resolution is hybrid:

1. Prefer a hand-authored scenario when available.
2. Use a reviewed pre-generated snapshot for a known library item.
3. Read a matching custom scenario from Redis.
4. Generate a new schema-constrained scenario only when needed.

### Output contract

A generated scenario contains enough information to render and run a practice:

- learner-facing title, description, and goal;
- AI role and difficulty;
- survival-keyword glossary;
- practical conversation tasks;
- example staff and learner phrases;
- intent and transcript-matching hints; and
- a small set of possible complications.

The server also maintains runtime instruction material used when authorizing Live practice. The public repository describes its purpose but does not reproduce it.

### Validation

After generation, the server:

1. parses the JSON response;
2. verifies required top-level fields;
3. normalizes optional strings and arrays;
4. rejects unusable phrases;
5. checks that keyword references point to declared keywords;
6. removes malformed steps; and
7. rejects a scenario that lacks enough valid practice structure.

The retry budget is bounded. Structural validation reduces integration errors but does not prove that every Mandarin phrase is pedagogically ideal.

## 2. Realtime role-play

### Authorization

Before a protected session begins, server code:

1. verifies the account or bounded guest path;
2. applies the relevant abuse controls;
3. checks practice entitlement;
4. resolves the trusted scenario;
5. assembles the Live configuration; and
6. mints a single-use credential locked to that configuration.

The browser receives session-scoped connection material, not the long-lived Gemini credential.

### Conversation behavior

At a product level, the AI is constrained to:

- play the other person in the selected travel scene;
- use short, beginner-appropriate Mandarin;
- understand imperfect Mandarin, pinyin-like speech, or an English fallback;
- respond to the learner before moving the practical task forward;
- avoid becoming a grammar lecturer mid-conversation; and
- introduce only a small, recoverable complication.

The exact instruction text is private. The interface—not the spoken character—provides pinyin, English, keywords, and teaching support.

### Audio and transcript events

The Live workflow produces separate streams of state:

- audio input from the learner;
- audio output from the AI;
- partial learner transcription;
- partial AI transcription;
- completed turns;
- playback completion; and
- connection/reconnection status.

React turns these events into stable transcript cards and task progress. Deterministic phrase and intent matching recognizes covered steps even when the conversation completes them in a different order.

## 3. Transcript enrichment

Prepared scenario lines already have reviewed Chinese, pinyin, English, and keyword metadata. When the AI improvises a line that does not match prepared content:

1. show the Chinese transcript immediately;
2. request structured pinyin and English for that exact line;
3. patch the existing card when enrichment succeeds; and
4. leave the original Chinese visible if it fails.

This prevents a mismatched translation from being borrowed from a different scripted step and keeps translation latency outside the spoken turn.

## 4. “Help me say it”

A learner can describe an intended message in English, Chinese, pinyin, or a mixture. The workflow returns one short practice target:

- Simplified Chinese;
- tone-marked Hanyu Pinyin; and
- a concise English meaning.

All required fields must be present before the result is accepted. Successful results are cached against the normalized learner intent and scenario context.

The target can also provide interpretation context for the Live session. That helps the model understand imperfect beginner audio without claiming the pronunciation was correct.

## 5. Expression coaching

After a learner completes a Mandarin turn, an asynchronous coach decides whether a natural rephrasing would be useful. A valid result can contain:

- whether there is a meaningful issue to surface;
- a recommended Chinese phrase;
- pinyin and English meaning; and
- one short explanation.

The recommendation should preserve the learner's intent and remain beginner-friendly. A card is displayed only when the response contains usable content. The workflow has its own authentication, rate limit, cache, and failure path.

This is transcript-level wording guidance. It does not objectively score tones, accent, pronunciation, or fluency.

## 6. Operational AI workflows

Private n8n workflows are isolated from the learner's realtime path.

### Feedback improvement

Feedback follows a persist-first design:

1. validate and rate-limit the submission;
2. save the original record;
3. add initial category, urgency, and routing metadata;
4. optionally notify the owner; and
5. forward the saved record to automation on a best-effort basis.

If email or n8n is unavailable, the feedback remains stored for private review.

### Owner command layer

An owner request is routed to the smallest relevant specialist lane, such as reliability, learner improvement, growth, or product insights. The system may return a diagnosis, checklist, research summary, or draft.

It is not granted general-purpose write access.

### Approval boundary

Automated:

- generate and cache a private practice scenario;
- run a Live role-play;
- add transcript captions;
- suggest a target or improved phrase;
- check entitlement and save usage;
- persist and classify feedback;
- perform a read-only status check; and
- prepare an internal draft.

Requires explicit owner approval:

- publish public content;
- change or deploy code;
- contact a learner or partner;
- launch advertising or spend budget;
- make a refund or account exception;
- reuse private learner feedback externally; or
- present a model-generated claim as measured product performance.

## Code-owned and model-owned state

| Concern | Owner |
| --- | --- |
| Authentication and authorization | Clerk plus server code |
| Subscription state | Signed Stripe event processing plus durable state |
| Usage enforcement | Server code |
| Scenario source and cache selection | Server resolver |
| Scenario language content | Structured text model plus validation |
| Microphone and playback lifecycle | Browser code |
| Conversation audio and turn-taking | Gemini Live |
| Task completion in the interface | Deterministic transcript matching |
| Translation and expression coaching | Structured text workflows |
| Feedback persistence | Server code |
| Feedback and operational drafts | Private workflow automation |
| Publishing, deployment, outreach, and spend | Human owner |

## Failure behavior

| Workflow | Validation | Cache | Fallback |
| --- | --- | --- | --- |
| Scenario generation | Schema plus runtime normalization | Pre-generated content and Redis | Bounded retry, known scenario, or controlled error |
| Target phrase | Required language fields | Content-derived | Keep the original learner intent and allow retry |
| Transcript enrichment | Required pinyin/English object | Content-derived | Keep Chinese visible |
| Expression coaching | Required recommendation object | Content and context | Remove the optional pending card |
| Live session | Auth, entitlement, request validation, constrained token | Credential is intentionally not reusable | Fresh token and capped reconnect |
| Subscription update | Signed webhook and durable write | Durable account mapping | Fail so the provider can retry |
| Feedback automation | Validated, persist-first record | Durable record | Skip unavailable downstream automation |

## Quality boundary

Structured output and validation reduce malformed states; they do not establish linguistic or pedagogical correctness. Ongoing quality work includes representative scenario review, pinyin and translation sampling, flagged-feedback review, cross-browser voice testing, and revalidation whenever model or SDK behavior changes.
