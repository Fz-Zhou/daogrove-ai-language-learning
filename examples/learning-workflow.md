# Example learning workflow

This example is completely fictional. It is not a production transcript and contains no real learner, account, session, provider, or analytics data. Actual model responses vary.

## Learner goal

A first-time traveler wants to check into a hotel, but the reservation may be difficult to find.

They choose:

> **Hotel check-in** — confirm the booking, show a passport, find the room, and ask for Wi-Fi.

## 1. Scenario preparation

The application first checks whether an authored or reviewed pre-generated scenario can satisfy the request. For a long-tail custom request, a text model would return a structured scenario that must pass validation before use.

A learner-facing scenario contains:

- **AI role:** hotel receptionist;
- **Learner goal:** complete check-in and get essential information;
- **Useful words:** `入住`, `护照`, `预订`, `房间`, `Wi-Fi 密码`;
- **Practice tasks:** request check-in, provide identity, confirm the booking name, locate the room, and ask about Wi-Fi; and
- **Possible complication:** the reservation cannot be found immediately.

Private runtime instructions are not part of this public example.

## 2. Secure session start

When the learner starts full practice:

1. Clerk supplies authenticated account context.
2. The server checks practice access and resolves the trusted scenario.
3. The server builds the approved Live configuration.
4. A single-use Gemini Live credential is minted for that configuration.
5. The browser opens its microphone through the Web Audio API.
6. Native audio and transcripts stream between the browser and Gemini Live.

The long-lived model credential never enters browser code.

## 3. Fictional conversation

| Speaker | Chinese | Pinyin | English |
| --- | --- | --- | --- |
| Receptionist | 你好，请问您要办理入住吗？ | Nǐ hǎo, qǐngwèn nín yào bànlǐ rùzhù ma? | Hello, would you like to check in? |
| Learner | 我想办理入住。 | Wǒ xiǎng bànlǐ rùzhù. | I'd like to check in. |
| Receptionist | 好的，请出示您的护照。 | Hǎo de, qǐng chūshì nín de hùzhào. | Okay, please show me your passport. |
| Learner | 这是我的护照。 | Zhè shì wǒ de hùzhào. | This is my passport. |
| Receptionist | 很抱歉，我这边查不到您的预订记录。请问预订名字是什么？ | Hěn bàoqiàn, wǒ zhèbiān chá bú dào nín de yùdìng jìlù. Qǐngwèn yùdìng míngzi shì shénme? | I'm sorry, I can't find your reservation. What name is it under? |
| Learner | 我的 booking 是 Alex。 | Wǒ de booking shì Alex. | My booking is under Alex. |

The learner's mixed-language answer communicates the intent, so the role-play can continue. A separate coaching workflow runs asynchronously; it does not pause the conversation.

The optional coach card suggests:

> **Recommended:** 预订名字是 Alex。
>
> **Pinyin:** Yùdìng míngzi shì Alex.
>
> **English:** The reservation is under Alex.
>
> **Why:** `预订名字` is a concise, natural way to identify the name attached to a reservation.

The learner tries the recommendation:

| Speaker | Chinese | Pinyin | English |
| --- | --- | --- | --- |
| Learner | 预订名字是 Alex。 | Yùdìng míngzi shì Alex. | The reservation is under Alex. |
| Receptionist | 找到了，谢谢。这是您的房卡，房间在八楼。 | Zhǎodào le, xièxie. Zhè shì nín de fángkǎ, fángjiān zài bā lóu. | I found it, thank you. Here is your room card; the room is on the eighth floor. |
| Learner | 谢谢。Wi-Fi 密码是多少？ | Xièxie. Wi-Fi mìmǎ shì duōshǎo? | Thank you. What is the Wi-Fi password? |
| Receptionist | Wi-Fi 密码在房卡上。 | Wi-Fi mìmǎ zài fángkǎ shàng. | The Wi-Fi password is on the room card. |

## 4. What the interface does during the exchange

### Partial transcript

While either person speaks, the interface shows a temporary live transcript. When the turn completes, it becomes a stable card.

### Prepared and improvised lines

Reviewed scenario phrases already include Chinese, pinyin, English, and keyword metadata.

If the AI improvises an unmatched line:

1. show the Chinese transcript immediately;
2. request structured pinyin and English for that exact text;
3. patch the existing card if enrichment succeeds; and
4. keep the Chinese visible if enrichment fails.

The voice session does not wait for this optional work.

### Task matching

Prepared steps contain deterministic intent and phrase hints. The application can recognize that the learner has:

- requested check-in;
- provided a passport;
- confirmed the reservation name;
- recovered from the missing-booking complication; and
- requested Wi-Fi information.

These tasks can be covered in the order the conversation naturally takes rather than through a fixed script.

### Keyword support

Relevant terms are highlighted as they appear:

- **入住** — `rùzhù` — check in;
- **护照** — `hùzhào` — passport;
- **预订** — `yùdìng` — reservation;
- **房间** — `fángjiān` — room; and
- **Wi-Fi 密码** — `Wi-Fi mìmǎ` — Wi-Fi password.

### Complication tracking

The missing reservation is recorded as the scene's unexpected turn. It appears in the review so the learner can see that they practised recovery rather than only repeating the ideal path.

## 5. Practice review

When the learner ends the session, the application builds a review from local conversation state.

It can show:

- the situation practised;
- whether the main task was covered;
- key phrases encountered;
- survival vocabulary;
- the complication that occurred;
- wording worth trying again; and
- an option to restart Live practice or replay a scripted demonstration.

The review is a practice snapshot, not a certified score or permanent learning record.

## 6. Automation and human judgment

This workflow can run automatically because its consequence is limited to a private rehearsal. Human review remains necessary for:

- investigating flagged language content;
- turning repeated learner feedback into a product decision;
- publishing claims about learning outcomes;
- contacting a learner; and
- changing production code, model configuration, or teaching policy.

The coaching suggestion is one useful conversational option, not the only correct sentence.
