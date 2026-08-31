# Product design

## Product brief

Daogrove is a voice-first Mandarin rehearsal product for people preparing to travel in China.

Its core job is:

> Help me practise the conversation I expect to have, so I am less likely to freeze when it happens for real.

The private product supports scenario selection, custom scenario generation, realtime voice role-play, bilingual transcript support, phrase coaching, and post-practice review.

This public document is a sanitized product case study. Its screenshots are direct captures of the implemented public interface using an authored demo scenario; any example transcripts, names, or metrics elsewhere are scripted or synthetic.

## Problem framing

Beginner travelers often prepare by memorizing phrases. That helps recognition, but a real conversation adds several demands:

- retrieve the phrase quickly enough to use it;
- understand a response spoken in unfamiliar wording;
- handle follow-up questions that change the expected sequence;
- listen, speak, read, and manage uncertainty at the same time; and
- recover from a small misunderstanding instead of abandoning the interaction.

A general-purpose AI chat does not automatically solve this. Without a clear role, goal, and level boundary, it can become too broad, too fast, or too helpful. It may explain the conversation instead of letting the learner participate in it.

Daogrove therefore treats each practice as a bounded real-world scene rather than an unrestricted tutor session.

## Product hypothesis

A short spoken rehearsal is most useful when it combines:

- a situation the learner expects to face;
- enough visual support to prevent an immediate dead end;
- an AI role-player that stays inside the scene;
- one manageable complication; and
- a concise review of phrases worth repeating.

This hypothesis guides the design but is not presented here as a proven learning outcome.

## Intended users

### Primary user

An English-speaking beginner or returning Mandarin learner who plans to visit China and wants practical preparation for a specific situation.

They may know a few words, rely heavily on pinyin, or recognize written phrases without being able to produce them comfortably.

### Adjacent user

A learner with passive vocabulary who wants low-pressure speaking practice before interacting with another person.

### Outside the current scope

Daogrove is not positioned as:

- a complete Mandarin curriculum;
- an exam-preparation platform;
- an advanced discussion tutor;
- a professional translation service; or
- a certified pronunciation-assessment tool.

Keeping this boundary narrow supports a concrete travel job rather than an undifferentiated “learn Chinese” promise.

## Jobs to be done

**Before a trip**

> Help me rehearse hotel, transport, restaurant, shopping, and service conversations I am likely to encounter.

**When I know the situation but not the words**

> Let me describe what I need to do and turn it into a usable practice scene.

**When I get stuck**

> Give me enough support to continue speaking without ending the conversation or switching to a separate lesson.

**After a practice**

> Show me the phrases that mattered and what I should try again next time.

## Design principles

### Start with speaking

The shortest path to the product's value is a spoken turn. Scenario browsing, account state, and setup should not obscure what the learner came to do.

Three entry modes lower risk progressively:

- **Scripted preview:** demonstrates the complete interface without an account, microphone, or model call.
- **Bounded guest challenge:** lets a visitor answer one real spoken prompt before sign-up.
- **Full practice:** unlocks the complete scenario, coaching, and usage-controlled Live session.

### Use context before curriculum

The organizing unit is a moment—checking into a hotel or explaining a destination—not a grammar topic. Vocabulary and sentence patterns appear because they are useful inside that moment.

### Scaffold without taking over

Chinese, pinyin, English meaning, and keywords are visible when helpful, but the spoken AI continues to act as the person in the scene. The learner can lean on the interface without turning the character into a live translator.

### Make uncertainty recoverable

The learner should know whether the application is connecting, listening, thinking, speaking, or reconnecting. Microphone failures and network interruptions need specific recovery paths rather than a generic error.

### Add realistic pressure carefully

A conversation should not be a fixed recital, but beginner practice should not become adversarial. Complications are small, plausible, and recoverable: a missing booking, a changed option, a request to repeat, or a delay.

### Do not overstate assessment

The system can recognize transcript overlap and suggest wording. It cannot infer a certified level or objective tone score from those signals. Feedback must describe what was actually measured.

## Core experience

| Stage | Learner need | Product response |
| --- | --- | --- |
| Entry | “I know the situation I need.” | Browse practical moments, tap a phrase, or search in English or Chinese. |
| Setup | “What am I practising?” | Show the scene, AI role, learner goal, and useful opening phrase. |
| Start | “Can I understand the experience first?” | Offer a scripted preview or bounded voice challenge alongside full practice. |
| Conversation | “What did they say?” | Stream role-play with Chinese, pinyin, English meaning, and relevant keywords. |
| Recovery | “I know my intent but cannot form the sentence.” | Generate a target phrase and let the learner try it aloud. |
| Complication | “What if the real exchange changes?” | Introduce one controlled surprise during the scene. |
| Review | “What should I remember?” | Summarize covered tasks, phrases, vocabulary, the path taken, and suggested retries. |

## Why the product is voice-first

The target problem occurs in speech. A text-only interface would avoid difficult engineering work, but it would also remove turn-taking, microphone confidence, listening pressure, and the need to produce language in time.

Voice is therefore primary; text is a support channel.

The learner can see:

- what the AI said in Chinese;
- how it is pronounced in pinyin;
- what it means in English; and
- which words are likely to be useful again.

This layered display lets learners choose how much help they need. It also creates a risk that they may read instead of listen, so support is kept concise and the spoken exchange remains the main task.

## Scenario design

A runtime scenario has a defined content contract:

- title, practical goal, and difficulty;
- role played by the AI;
- beginner-level survival vocabulary;
- several communicative tasks;
- example staff and learner phrases;
- intent and phrase-matching hints; and
- a small set of possible complications.

Tasks form a checklist, not a script. The AI can respond to the learner's order and wording while keeping the exchange within the scenario.

The product combines two content strategies:

- **Authored and pre-generated scenarios** support important first-use experiences where startup speed and predictable quality matter.
- **Generated scenarios** allow practice for an intent not already in the library.

Generated output must pass structural validation before it becomes runnable. This improves consistency but does not replace language-quality review.

## Conversation behavior

The AI acts as the person the learner would meet: receptionist, driver, server, cashier, or another role appropriate to the scene.

At a product level, the conversation should:

- use short, beginner-paced Mandarin;
- understand imperfect Mandarin, pinyin-like speech, or an English fallback;
- respond to the learner's intent without immediately switching to English;
- react naturally before moving the practical task forward;
- avoid reciting a fixed dialogue; and
- introduce no more complexity than the learner can reasonably recover from.

The exact production instructions are private and are not reproduced in this repository.

## Learning-support system

### Transcript cards

Partial transcript states make the interface responsive. Completed turns become stable cards with Chinese first, then pinyin and English meaning.

### Survival keywords

Each scene identifies a small set of high-value words. Keywords are attached to relevant turns rather than displayed as an unrelated vocabulary list.

### “Help me say” support

When a learner has an intent but cannot form the sentence, they can request one short target phrase, listen, and try it aloud. This is a recovery mechanism, not a separate lesson.

### Expression coaching

After a Mandarin turn, a supporting workflow may suggest more natural wording and briefly explain the difference. The feedback is framed as wording guidance, not as an objective pronunciation or tone assessment.

### Review

The review records the path through the scenario instead of awarding an artificial grade. It can show:

- whether the practical mission was covered;
- phrases used or encountered;
- survival keywords;
- the complication that occurred; and
- phrases worth practising again.

## Failure and recovery design

Voice products fail in ways ordinary forms do not. Daogrove distinguishes:

- microphone permission denied;
- no microphone found;
- microphone already in use;
- authentication or usage limit reached;
- scenario generation failure;
- realtime connection failure; and
- an unexpected session drop.

Where possible, the interface explains a concrete recovery action. An interrupted connection reuses the same logical practice identity, preventing a reconnect from being treated as a new practice.

The browser audio lifecycle also requires explicit cleanup: microphone tracks, audio contexts, scheduled playback, and pending requests are released when the learner stops or leaves.

## Trust, privacy, and safety

- Long-lived provider credentials remain on the server.
- Realtime access uses short-lived, single-use credentials restricted to the intended configuration.
- Identity, entitlements, and usage rules are enforced server-side.
- First-party product events focus on behavioral milestones rather than raw learner audio.
- The application does not add realtime microphone audio to its own storage.
- Generated scenarios are validated but remain subject to language-quality limitations.
- Operational automation prepares analysis and drafts; sensitive external actions remain owner-controlled.

Learner speech is still processed by the selected AI provider during a Live session. Provider-side handling depends on the deployment configuration and applicable provider terms.

## Accessibility considerations

Implemented considerations include:

- mobile-first responsive layouts;
- text labels in addition to color;
- explicit microphone and connection states;
- semantic buttons and form controls;
- reduced-motion behavior for animated landing elements; and
- visible written support for spoken content.

This case study does not claim a completed accessibility audit. Live-status announcements, multilingual screen-reader behavior, keyboard flow during realtime practice, and pinyin legibility need continued testing.

## Product instrumentation

The private implementation records an activation funnel around events such as:

- landing and scenario entry;
- practice call-to-action;
- microphone permission;
- practice start;
- first learner speech;
- first AI response;
- practice completion; and
- post-practice feedback.

These events are intended to answer product questions:

- Can a new visitor reach a spoken turn?
- Where do microphone or session failures occur?
- Do learners finish a scenario after starting?
- Which entry experiences lead to practice?
- Is the review useful enough to prompt another attempt?

No production counts, conversion rates, traffic data, revenue figures, or user-level records are included in this repository.

## Key tradeoffs

### Direct realtime connection vs. full server audio proxy

A scoped browser-to-provider connection avoids routing every audio frame through the application server. It also requires careful credential constraints, synchronized session configuration, client audio handling, and reconnect logic.

### Generated flexibility vs. authored predictability

Generation supports unusual learner needs, but output quality can vary. Authored scenarios provide a controlled entry point, while schemas and validation reduce structural failures elsewhere.

### Visible translation vs. listening focus

English meaning helps a beginner continue but can pull attention away from Mandarin audio. The design makes translation available without asking the spoken AI to repeat every turn bilingually.

### Interpretable matching vs. formal assessment

Intent hints and transcript matching provide fast, explainable feedback. They cannot establish tone accuracy or pronunciation quality and must not be presented as if they can.

### Immediate travel value vs. long-term curriculum

Scenario practice can be useful shortly before a trip. By itself, it does not create structured progression across vocabulary, grammar, listening, and spaced review.

## Current limitations and next hypotheses

- Realtime quality depends on microphone input, browser audio behavior, network conditions, and model availability.
- Transcription can misread accented, quiet, or incomplete speech.
- Generated scenarios can be structurally valid while still containing awkward language.
- The learner experience does not yet include a complete persistent practice history or proficiency model.
- Product instrumentation describes behavior; it does not prove learning effectiveness.

Potential next experiments include saved practice history, spaced phrase review, evidence-based pronunciation feedback, automated language-quality checks, broader accessibility testing, and end-to-end recovery tests. These are hypotheses, not published commitments.
