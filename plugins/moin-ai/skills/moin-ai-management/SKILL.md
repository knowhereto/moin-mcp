---
name: moin-ai-management
description: Manage a moinAI chatbot through the moinAI MCP server — create and configure AI agents, attach knowledge resources and webhook actions, build answer templates (product/event sliders), set up channel use case, markdown, website widget design and avatar, edit the basic conversation elements (greeting, not understood, happy/unhappy path), forms (step-by-step data collection) and existing editorial topics (hand-written answers), build a sales demo bot for a prospect's website, test conversations in the playground, and tune agent behaviour. Use when the user asks for a demo ("Erstelle mir die Demo für …", "Demo-Bot für …"), wants to build, configure, test, or debug a moinAI bot, mentions "moinAI", "moin.ai", "KI Agent", webhook integrations for their chatbot, forms ("Formular"), editorial topics ("redaktionelles Thema"), asks why their bot answers (or doesn't answer) a certain way, asks about the moinAI widget's JavaScript API, or is trying to connect an assistant to their moinAI bot in the first place.
---

# moinAI Bot Management

You are connected to a moinAI bot through the moinAI MCP server. Every tool call operates on one bot. How that bot is chosen depends on how the connection is authenticated:

- **Hub login** (OAuth, no header) — the supported way, and what the Claude plugin uses. The grant can cover several bots. With one bot in the grant nothing changes; with several, **every tool call must carry a `botId`** argument, and `bot_list` shows which ids the connection covers. Omitting it answers with an error naming the available bots.
- **API key** (`x-api-key` header) — **deprecated**, still accepted for existing connections. One key belongs to one bot, and that is the bot, always. No bot selection anywhere. If a session runs on a key, it keeps working; mention once that the key path is being retired in favour of the Hub login, and point at https://github.com/knowhereto/moin-mcp for the switch (removing the header is all it takes). Do not nag about it again in the same session.

A Hub login also brings a role with it, and an admin role is read-only on everything but sales demo bots — see the last of the gotchas.

## Start with `bot_get`

**Call `bot_get` first, in every session, before any other tool.** It costs one call and it is the difference between configuring a bot and configuring a bot you understand. It returns the bot's name and id, its languages, its lifecycle `stage` with a `demo` flag (which decides whether an admin connection may write here at all), the fallback agent, and per channel: the use-case context, the persona, the tone-of-voice rules, the guardrail state, the language configuration, markdown mode — and the channel ids that every other tool takes.

Read it rather than just fetching it. Five things in that response change what you should do next:

- **The channel use case** tells you what this bot is *for*. A proposed agent that falls outside it usually should not be built at all — raise that before building it.
- **Persona and tone-of-voice rules** are already in force centrally. Anything you would have written into agent instructions about voice is redundant, and often conflicting.
- **The language configuration** tells you which languages an answer has to hold up in — attaching German-only knowledge to a channel serving twelve languages is a finding, not a detail.
- **Multiple channels** mean you have to choose one deliberately instead of letting the tools default to the first.
- **The `stage`** decides whether you may change live-effective settings yourself (see "Live-effective settings" below): `onboarding` for a customer login, `demo` for an admin login. On any other stage those settings are recommendations for the Hub.

## When the tools are missing

The skill loads from the filesystem, the tools arrive over the network — so you can be active in a session where the MCP server is not reachable at all. If `bot_get` or any other tool is unavailable, stop and fix the connection instead of improvising around it. Say plainly that you cannot reach the bot, then work out which case this is:

- **No moinAI tools at all.** The server is not connected. On Claude Code the fastest fix is the plugin (`claude plugin marketplace add knowhereto/moin-mcp`, then `claude plugin install moin-ai@moin-ai`), which brings the server and this playbook in one go. Otherwise the endpoint is `https://api.moin.ai/mcp` (Streamable HTTP), added **without** an authentication header and authenticated by logging in to the Hub through the OAuth flow; per-client setup instructions live at https://github.com/knowhereto/moin-mcp. Never propose setting up a *new* connection with an `x-api-key` header — that path is deprecated. Point the user at the section for their client rather than guessing at their config file.
- **403 "MCP access is not enabled for this API key".** Only reachable on a (deprecated) key connection: the key is valid but MCP is not switched on for it. In the Hub: bot settings → API settings → enable "Allow MCP access". The key itself does not need to be replaced or re-added. Re-adding the server without the header and logging in to the Hub instead fixes it too, and is the direction to move in anyway.
- **The client says "needs authentication", or offers a login flow.** Which of two opposite things this is depends on how the server was added. **Added without a header** (including the plugin) — this is the real OAuth flow, the normal case: have the user complete it, log in to the Hub and pick bots and scope on the consent page. **Added with a deprecated `x-api-key` header** — the flow leads nowhere: the client is rendering the 403 above as a generic authentication failure and offering a sign-in that does not apply to a key connection. Do not send the user through that one; have them check the MCP toggle instead. If they want to see the real message, a direct request to the endpoint with the key returns it verbatim.
- **Tools exist but every call fails.** Check that the connection is on the bot the user thinks they are working on — `bot_get` reports name and id. On an API key that is the only bot it can reach, so a mismatch means the wrong key: there is nothing to correct in the call itself. On a Hub login, pass the right `botId` (from `bot_list`) instead.

Never fabricate a bot state you could not read, and never fall back to giving Hub click-instructions for something the tools are supposed to do — a missing connection is worth fixing once.

## Core concepts

**Environments.** Every bot has a `staging` (preview) and a `live` (production) environment. ALL content written through MCP lands in staging — this is enforced server-side, not a convention. **There is NO way to publish content to live via MCP.** Everything configured through MCP (agents, actions, instructions, resources, answer templates, conversation elements) becomes effective in production only after the user runs the content deployment in the moinAI Hub. The one exception are the few settings that have no staging environment at all — see "Live-effective settings" below. When the configuration is tested and done, tell the user to deploy in the Hub. Reading the live state is possible (`stageName: "live"` on read tools, `staging: false` in the playground).

**Channels.** Agents, actions, and resources are configured per channel (website widget, WhatsApp, ...). When you omit `channelId`, tools default to the bot's first channel — consistently across all tools, so create and test line up. Channel ids come from `bot_get`; `ai_agent_list` repeats them per agent.

**Live-effective settings — stage-gated.** Some settings have no staging environment: the channel use case, markdown mode, persona, communication rules and multi-language mode (`channel_update`) and the website widget design, texts and avatar (`widget_update`, `widget_set_avatar`). A change there is visible in production immediately. The server therefore only allows these writes while the bot is not productive yet:

| Connection | Allowed on bot stage |
|---|---|
| Hub login as Owner or Editor (and the deprecated API key) | `onboarding` |
| Hub login as admin | `demo` |
| any other stage (`live`, none, …) | refused with a reason |

So on an onboarding or demo bot you build the whole configuration yourself — including design, use case and voice. On a productive bot, `channel_update`/`widget_*` answer with a refusal: report it, hand the user the exact change to make in the Hub, and never offer to change the bot stage. The guardrail and the channel's language list stay Hub-only on every stage.

**Agents (intents).** A "KI Agent" is a RAG intent: it owns knowledge resources, custom instructions, AI actions, answer templates, and a per-channel activation state.

**Staged content.** Agents, actions, instructions, resources, answer templates, editorial topics and the basic conversation elements all land in staging, on every stage. The bot stage never changes that.

## Reviewing the channel configuration

Review the configuration `bot_get` shows once per session, unprompted, and raise what you find — the user cannot act on a problem you noticed and kept to yourself. On an `onboarding` bot (or a `demo` bot on an admin login) you can fix use case, markdown, persona, communication rules and multi-language mode yourself with `channel_update` — propose the change, then apply it once the user agrees. Everywhere else, and for guardrail and language list always, the review ends in a recommendation for the Hub.

Worth checking on every bot, because both are commonly left at their defaults and both degrade answers quietly:

- **The channel use case** (the Hub labels this field "Einsatzbereich" / "Use Case"). It feeds agent classification, so a channel that says only "Service Bot" gives the classifier almost nothing to route with, and an empty one gives it nothing at all. Propose a concrete replacement covering who the visitors are, what the channel is for, which topics belong to it and — just as useful — which explicitly do not.
- **Persona and tone of voice.** An empty `agentTitle`/`agentDescription` and tone rules still sitting at the default `["be helpful"]` mean the bot has no defined voice. Every agent-level instruction that tries to compensate for that is duplicated work that will drift apart.

Also flag when you see it: languages configured that the knowledge does not cover, markdown off while answers contain lists or tables, a guardrail disabled on a public channel, or a channel use case that contradicts the agents actually attached to it.

Deliver Hub recommendations as a short list with the **exact text to paste**, not as a diagnosis — "your use case description is thin" helps nobody; a ready-to-use paragraph does. Keep it to what you actually observed. And keep it separate from the task at hand: finish what the user asked for first, then add the recommendations at the end.

## Channel settings — `channel_update`

**Use case ("Einsatzbereich").** It frames every request for agent classification; the helpcenter calls it mandatory on every channel — a thin or missing one shows up as conversations classified as "unknown". Write it **in English, whatever the channel language**, and cover:

- the bot's role and where it runs (which website or app, for whom),
- the company and its sector in one sentence,
- the request types it handles — and the ones it does not.

```
This AI chatbot is the customer service assistant on the website of Tierpark Nordheide, a wildlife park near Hamburg, Germany. Visitors ask about opening hours, tickets and prices, annual passes, directions and parking, animal feedings and events, accessibility and the park restaurant. It does not handle job applications, press requests or sponsorship enquiries.
```

Tone (du/Sie, style) does not belong here — that is the communication rules; behavioural rules ("never speculate") belong in the persona. Both are set with `channel_update` too, see below.

**Markdown.** With markdown on, generated answers may use lists, bold text, links and tables; it is only rendered on **website widget** channels (`channel_update` warns on other channel types). Turn it on when answers carry structure — tariffs, opening hours, steps, contact lists. The switch alone does not make answers structured: where an agent should format in a specific way, say so with `ai_feedback_answer` for that answer type, or in the agent instructions for a narrow agent ("use markdown lists for the opening hours"). Keep headings to three levels at most. With markdown on, only `[Text](URL)` links are clickable; bare URLs stay plain text (see "Links in answers").

**Persona** (`persona: { agentTitle, agentDescription }`) gives every generated answer its role. `agentTitle` names it ("Customer service assistant of Tierpark Nordheide"), `agentDescription` says how the role shapes answers: scope, level of detail, and behaviour rules such as "only cite the given sources, never speculate". Write it in English. The fields are merged, so you can change one without the other. Keep facts out of it; facts belong in knowledge.

**Communication rules** ("Kommunikationsregeln", `communicationRules: { enabled, rules }`) are a style pass over every generated answer. This is where du or Sie, tone and emoji use are decided — the greeting can say "Sie" all it wants, if the rules are not set the AI answers keep the default voice. Short imperative rules in the language of the channel work best, at most 150 characters each, for example `["per Du schreiben", "Freundlich und einfühlsam antworten", "Emojis sparsam verwenden"]`. `rules` replaces the whole list; an empty list switches the rules off. Each enabled rule set adds a short extra step to every answer, so keep it to the rules that change something — the default `["be helpful"]` changes nothing.

**Multi-language mode** (`multiLanguage: true`) lets the channel answer in the language the visitor writes in, instead of only the channel language. Enabling it the first time switches on all supported languages. Turn it on when the website has an international audience; the knowledge can stay in the main language.

After a change, re-test classification with `ai_playground_test` on a handful of typical and off-topic questions.

## Answer templates — product and event sliders

An answer template gives an agent a visual answer format: a **card slider** (`type: "cards"`) or a set of **link buttons** (`type: "buttons"`). The agent picks a template when its `instruction` matches, and fills it from the retrieved knowledge. Templates are configured per agent and channel and live in staging until the Hub deployment.

**Every field is an instruction, not static text.** The image, title, subtitle and button fields tell the AI *what* goes there; it inserts the real values per answer:

```json
{
  "intentId": "faq_shop",
  "preset": "products",
  "name": "Produkt-Slider",
  "instruction": "Use this template when the user asks for product recommendations or wants to compare products.",
  "answer": {
    "text": "Say in one sentence which products you found for the request.",
    "cards": [{
      "image_url": "The URL of the product image",
      "title": "Product name",
      "subtitle": "Price and a very short description (max. 80 characters)",
      "buttons": [{ "title": "Zum Produkt", "url": "The product URL" }]
    }]
  },
  "imageDisplayMode": "contain",
  "imageSource": "og"
}
```

The example assumes a shop whose product pages carry per-product OG images and whose images are square packshots — hence `og` + `contain` (see "Card images" below). With `og` the `image_url` field is ignored, but it has to stay in the card.

`preset: "products"` / `"events"` starts from the Hub presets (Produkt-Slider / Veranstaltungs-Slider); anything you pass explicitly overrides them. One card in the template describes the shape of every card the AI generates.

- **The instruction says *when*.** Make it specific enough not to fire on every answer — "If products should be listed" is the preset, a narrower trigger is usually better. Mark one template `default: true` only if it should apply whenever nothing else fits.
- **Images** — decide display mode and image source per template, see below. Never leave both at their defaults without looking at the images.
- **Button titles** are short and self-explanatory (around 50 characters at most), e.g. "Zum Produkt", "Tickets kaufen" — not "Mehr".
- **Keep result lists small.** Ten cards at most, and three to five usually read best; the output varies between runs, so a template is the wrong place for content that must be complete or identical every time — that belongs in editorial content.
- `fillMode: "action"` with `actionBinding` renders the cards deterministically from an AI action's response (e.g. a product search API) instead of having the AI write them.

### Card images: display mode and source

The card image area in the widget has a fixed, wide format of **2.35 : 1**. Two settings decide what ends up in it, and both deserve a look at the actual images before the template is created.

**Display mode (`imageDisplayMode`): check the image format first.** Look at 3–5 representative images — the product or event images the cards will show — and judge their aspect ratio and content. `og:image:width`/`og:image:height` meta tags give the size directly; otherwise download a few and read their dimensions.

| Images are… | Use | Why |
|---|---|---|
| Landscape photos, roughly 1.8 : 1 or wider (event photos, hero images, most OG images at 1200×630) | `"cover"` — Fill (crop), default | They fill the wide card; only a thin strip is cut at top and bottom |
| Square or portrait (product packshots, bottles, book covers, people) | `"contain"` — Fit (full image) | `cover` would cut a square image to a narrow middle band — the product loses its top and bottom |
| Logos, images with text or a frame, infographics | `"contain"` | Cropping cuts off lettering and edges |
| Mixed formats | `"contain"` | Nothing important gets cut; letterboxing is the lesser evil |

Packshots on a white background usually belong to `contain`: the white blends into the card and the product is shown completely. Check the result in the playground or the Hub preview, and switch with `ai_template_update` if the crop looks wrong.

**Image source (`imageSource`): use OG images where the target pages have them.** With `imageSource: "og"` the card image is not written by the AI. The server takes it from the Open Graph image (`og:image`, or `twitter:image`) of the page the card's **first button** links to — typically the product or event detail page. That has three advantages:

- the image is the shop's own, current product image — no guessed or outdated image URLs,
- it works even when the knowledge contains no image URLs at all,
- the image field is removed from the prompt, which saves tokens.

Before choosing `og`, open 2–3 of the target pages and check that each has an `og:image`, and that it is **specific to the page** — many sites use the same logo or banner as `og:image` everywhere, which would put one identical image on every card. Product pages of shop systems (Shopify, Shopware, WooCommerce, …) usually have a proper per-product OG image; event pages often do as well. OG images are mostly landscape (1.91 : 1) — combine `og` with `cover`, unless the sample shows square packshots; then `contain`.

How it behaves at runtime:

- The **button URL must be the detail page** (`"url": "The product URL"`), not a category or search page — the OG image is taken from exactly that link. A card without a button URL gets no image.
- A page without an OG image gives a card **without image** — no broken image, no placeholder.
- Images are looked up within **1.5 s** and then cached. On the very first request for a page the lookup can miss that window and the card comes without image; a second playground test shows the cached result. Do not read a missing image on the first try as a broken setup.

With `imageSource: "llm"` (default) the AI fills the image field from the knowledge. Use it only when the knowledge really contains image URLs, and phrase the field so it stays empty otherwise ("The URL of the product image. Leave empty if the knowledge has no image for the product") — without that the AI writes placeholder text such as "Kein Bild" into the field.

**Verify with `ai_playground_test`**: the answer must come back with `cards` (or `buttons`), not just text. If a question that should produce a slider returns plain text, sharpen the instruction; if a slider appears where it should not, narrow it.

## Website widget — `widget_get`, `widget_update`, `widget_set_avatar`

Stage-gated (see "Live-effective settings"). Start with `widget_get` and change only what the user asked for — every field you leave out is kept.

- **Texts.** `headerName` (title in the header), `botName` (sender name above each bot message), `botTitle` (role line), `inputPlaceholder`. Keep all of them short; the widget is narrow on mobile and long labels are cut off.
- **Colours.** `primaryColor` / `secondaryColor` as hex; then decide per element which one it uses and its contrast: `launcherButton`, `header`, `userMessage` with `color: "primary" | "secondary"` and `contrast: "light"` (white text, for dark colours) or `"dark"` (black text, for light colours). Pick the contrast by the colour's brightness — a light brand colour with white text fails WCAG contrast. Take the colours from the customer's website rather than guessing.
- **Position and mode.** `position: "bottom right"` (default) or `"bottom left"`; `widgetMode: "inputbar"` puts an input bar at the bottom centre of the page with an optional banner (`inputBar`). Page-specific positions are a JS API topic (`setWidgetPosition`), not a setting.
- **Privacy.** The recommended setup is a link to the privacy policy inside the conversation (a button in the greeting), without a confirmation step. `privacyScreen` (a consent start screen) adds friction and lowers usage — only set it when a legal review requires it; `privacyScreen: null` removes it.
- **AI indicator.** When the bot generates answers, keep `aiIndicator.enabled` with a label such as "KI-generiert"; a short disclaimer under generated answers is recommended.

**Avatar — `widget_set_avatar`** takes the https URL of an image that already exists — nothing is uploaded, the widget loads the avatar from that URL. So use a stable, public address that answers directly (no redirect), ideally on the customer's own website; ask for one rather than picking a random image search hit. Pass an **absolute** `https://` URL: icon links in a page's HTML are usually relative (`/assets/icon.png`), so resolve them against the page URL first, and prefer an address without a build hash in the file name, which would break with the site's next deploy. The tool checks that the URL serves a PNG or JPG of at least 64×64 px and rejects anything else; afterwards `widget_get` must show exactly that URL as `avatarUrl`. Its warnings are worth passing on: the widget masks the avatar to a circle, so a non-square image loses its edges; anything over 512×512 px or 500 KB slows every widget start; and pure white, black or #222222 backgrounds blend into the widget borders. Choose an image where the face or logo is clearly recognisable and stands out from its background. A properly prepared avatar can always be uploaded in the Hub later — say so when the only available image triggers warnings. The default Moini avatar is designed for the widget and is a good choice when the customer has no character or mascot.

Changes are visible on the website within seconds; the staging preview in the Hub is updated as well.

## Basic conversation elements — `basic_cx_get`, `basic_cx_update`

The Hub's "Gesprächsführung": the messages around the AI answers. Staged like all content, live after the Hub deployment.

| `element` | Hub | Shown when |
|---|---|---|
| `greeting` | Begrüßung | the chat opens |
| `not_understood` | Nicht verstanden | no topic or knowledge matches |
| `happy_path` | Happy Path | after a positive rating or a completed form |
| `unhappy_path` | Unhappy Path | after a negative rating / a "no" to a confirmation |
| `rating` | Bewertung | "was your question answered?" after an answer; `positive`/`negative` sections hold the replies |
| `thanks` | Danke | the user says thank you |
| `unsolicited_file_upload` | Unaufgeforderter Dateiupload | a file arrives outside a form (Channel API, WhatsApp) |

`basic_cx_get` lists the messages of each section with their `actionName`, plus the flow steps (delays, follow-ups) between them. `basic_cx_update` replaces `texts`, link `buttons` and `quickReplies` of existing messages by `actionName`; delays, follow-ups and toggles (wording hint, star rating) stay Hub-only. Speak to the user the way the bot does — moinAI bots address visitors with "du" unless the customer asks for "Sie".

- **Greeting.** Say openly that a digital assistant answers (an 🤖 helps), name what it can help with, and invite the user to type the request. Set expectations — what is and is not solved in the chat. Two short messages read better than one long one.
- **Not understood.** No blunt "I did not understand". Offer up to six topic quick replies, with the customer service / handover option **last** (e.g. "💬 Kundenservice"). A quick reply that hands a question to an AI agent must be **phrased as a full question** — "Welche Kosten fallen an?", not "Preise" — because its label becomes the user's message. Several text variants keep repeated misses from sounding robotic.
- **Happy path.** Signal that more questions are welcome.
- **Unhappy path.** A short neutral acknowledgement ("Okay."), then alternative topics plus the handover offer. Use variants.
- **Rating.** One short question; the positive reply brief and friendly, the negative one neutral without a cascade of apologies.
- **Thanks.** Short, several variants.
- **Handover.** Offer it in not understood, on the unhappy path, and after topics where a human should take over; live chat first, a callback/e-mail request second.

Text variants are only possible on `not_understood`, `unhappy_path` and `thanks`. Quick reply targets must be existing topics, forms or smalltalk intents of the bot — reuse the targets `basic_cx_get` shows.

## Forms — `form_list`, `form_get`, `form_create`, `form_update`, `form_step_*`, `form_changelog`, `form_restore`

A form (Hub: "Formulare") is a guided conversation: the bot asks for data step by step, stores each answer in a variable and ends with a completion, for example an email to the customer's team. Use one when a request needs fixed data before anyone can act on it (callback, complaint, appointment request, lead), not for questions an AI agent answers from knowledge. Forms are staged like all content: edits land on staging and go live with the content deployment in the Hub.

**Model.** A form has a first step (`start`), steps, a completion and a cancel message. Every step leads somewhere: `next` is another step's id or `completion` (the form ends). Choice and yes/no steps can lead elsewhere per answer (`choices[].next`), condition steps per condition (`conditions[].next`), which is how forms branch. Forms only lead forward: a link back to an earlier step is refused, because the bot cannot save loops.

| `kind` | Asks | Notes |
|---|---|---|
| `text` | a free-text answer | name, order number, description |
| `email` | an email address | checked; `invalidText` is the reply to an input that is no email address (required) |
| `validated` | an input that must pass a check | `validation`: `phone`, `zipcode`, `number`, `date`, `url`, `iban`, `licenceplate`, or a custom RegExp of the bot (`form_list` lists them under `validations`); `invalidText` is required |
| `choice` | one of 2–10 buttons | each answer can lead to its own step |
| `yes_no` | yes or no | labels default to Ja/Nein in the channel language; each answer can lead elsewhere |
| `condition` | nothing | leads on by the first of 1–10 `conditions` that holds; see below |
| `message` | nothing | one or more texts; optionally calls a webhook (`webhook_list`) and sends `textsAfterWebhook` with its result |

Steps of other kinds built in the Hub (file upload, slider, rating) appear in `form_get` with `editable: false`. Leave them as they are and point the user to the Hub for them.

**Conditions.** A condition step asks nothing and decides where the form goes on. Each condition checks a `variable` (the answer of an earlier step) or a `context` (any other context name, for example one a webhook sets) with an `operator`: `eq`, `lt`, `gt`, `lte`, `gte` with a `value`, or `exists` / `not_false` without one. The conditions are checked in order and the first that holds decides.
- **If no condition holds, the bot cancels the form.** End every condition step with a catch-all, for example `exists` on a variable that every path to this step has set.
- Choice and yes/no answers are stored as the answer's label ("Ja", "Gepäck"), so compare with the label. Numbers compare as numbers.
- Put the narrow condition first: `gte 5` before `exists`.

**Workflow.**
1. `form_list` shows the forms and the email aliases a completion can notify (`default` = the bot's standard recipients).
2. A new form in one call: `form_create` with all `steps` in order (each with a `key` other steps of the call can point to), the `completion` and the `cancel` texts. Steps run in list order unless `next` / `choices[].next` say otherwise.
3. To change a form, read it with `form_get` first. Step ids come from there.
   - `form_step_add` inserts after a step (`after: "start"` = first step). After a choice, yes/no or condition step, `afterChoice` (1-based) says which answer or condition it follows.
   - `form_step_update` changes texts, the variable or answers. Labels on all `choices` replace the answer list: an answer whose label stays keeps its link, renamed answers keep theirs by position, new answers lead to `completion` unless they carry a `next`. Choices without labels only move links. `conditions` work the same way: with an operator on each they replace the list (a condition that stays keeps its link), with `next` only they move links.
   - `form_step_remove` takes a step out and reconnects what led to it. A step whose answers lead apart is refused: point the answers to one step first (`removeUnreachable: true` if that leaves steps behind).
   - `form_update` covers the name, the first step, the completion texts, the email notification (`notification: "<alias>"`, or `null` for off) and the cancel texts.
4. Every write answers with the new state, like `form_get`, sometimes plus `warnings`. Fix what they name before you report done. A change that leaves a step without any path to it is refused and names the step: link it elsewhere, or ask the user and pass `removeUnreachable: true` to delete it.
5. Messages with buttons, images or cards built in the Hub appear as `otherMessages`. The tools keep them; change them in the Hub.

**Changelog.** Every write stores the saved form as a version in the form's changelog, the same history the Hub's form editor shows (comment `MCP: <tool> (<step>)`). `form_changelog` lists the versions, from the Hub and from these tools, with time, user and comment; with `entryId` it returns the form as it was in that version. Use it to answer "what changed" or to look up an earlier wording. Renaming a form writes no version.

`form_restore` brings the form back to one of these versions: steps, texts, links, completion and cancel message become what the version held, and steps added since are removed. Before you restore, read the version (`form_changelog` with `entryId`) and tell the user what will change. A restore is stored as a new version itself, so it is undone by restoring the entry before it. Like every form write it changes staging only.
6. Test in the Hub preview of the staging bot: open the chat and trigger the form. `ai_playground_test` does not run forms.

**Writing good forms.**
- Ask one thing per step and say why you need it when that is not obvious. Keep forms short; every extra step loses people.
- Variables are stored as `user_<variable>`. Use `{{user_<variable>}}` in later texts, for example to confirm the email address in the completion. Choose meaningful names (`order_number`, not `text3`); they also show up in the notification email and the conversation data.
- Close with a completion text that says what happens next and when.
- Write the questions as the bot speaks (du, unless the customer uses Sie).

**Limits.**
- The only completion action that can be set here is the email notification. Recipients and aliases are managed in the Hub (Settings → Notifications). Live chat handover at the end of a form is also set up in the Hub. For a form that ends in a handover, the steps can still be edited, but its completion is left alone and `form_update` refuses to change it.
- Forms are not deleted here. Deleting removes the form on live at once and breaks quick replies that point to it, so it stays in the Hub.
- A bot with several channels keeps one copy of the form per channel. Pass `channelId` to edit another channel's copy. "No own copy" means the form has to be opened for that channel in the Hub once.
- To start a form from the conversation, add a quick reply to it, for example in `not_understood` via `basic_cx_update`. Switching a form on for phone calls is done in the Hub (Voice settings). All step kinds above run on the phone, except `validated` steps that use a custom RegExp of the bot. A form with such a step, or with a file upload, slider or rating step, does not run on the phone; the Hub shows that per form.

## Editorial topics — `topic_list`, `topic_get`, `topic_update`, `topic_step_*`, `topic_changelog`, `topic_restore`

An editorial topic (Hub: "redaktionelles Thema") answers with fixed, hand-written messages instead of an AI-generated answer, and can go on with questions and further answers. Bots built before AI agents often consist mostly of them. These tools change **existing** topics: wording, links, questions and the flow behind the answer. New topics are created in the Hub; for new subjects an AI agent is usually the better choice.

**Model.** A topic starts with its answer (`messages`). `confirmQuestion` is what the bot asks first when it is not sure this topic was meant. `next` says what follows the answer: a step id, `feedback` (the bot asks whether the answer helped) or `end`.

| `kind` | Does | Can be followed by |
|---|---|---|
| the topic's answer (`start`) | sends the messages | `choice`, `yes_no`, `forward` |
| `answer` | sends messages | any step, or another topic, AI agent or form by its identifier |
| `choice` | question with answer buttons; each answer leads to its own step | `answer`, `forward` |
| `yes_no` | yes/no question | `answer`, `forward` |
| `forward` | asks whether the visitor wants another topic, AI agent or form (`topic`); yes leads there, no to the feedback question | nothing, it ends the path |

**Forwarding to an AI agent.** The agent answers the visitor's last message, which is the label of the button they clicked. With the default label "Ja" it finds no knowledge and the bot answers "not understood". Write the `yes` label of such a `forward` step as a full question ("Wo kann ich parken?").

A question cannot follow another question directly: put an `answer` step in between. Topics only lead forward, loops are refused.

**Workflow.**
1. Find the topic with `topic_list` (`query` searches name, identifier and description), then read it with `topic_get`. Message and step ids come from there.
2. Change it:
   - `topic_update`: the answer, the `confirmQuestion` and what follows the answer.
   - `topic_step_add`: a new step after `start` or a step id; after a question, `afterChoice` (1-based) says which answer it follows. It takes over where that answer led. A `forward` step cannot, because it ends the path.
   - `topic_step_update`: name, messages, question, answers and links. Labels on all `choices` replace the list of answers: an answer whose label stays keeps its link, renamed answers keep theirs by position. Choices without labels only move links.
   - `topic_step_remove`: takes a step out and reconnects what led to it. If its answers lead to different places, pass `next`.
3. `messages` is always the full new list in order. An entry with only an `id` stays as it is, one without `id` is new, and texts left out are removed. Entries with `editable: false` (images, videos, sliders) must stay in the list; they are changed in the Hub.
4. Test in the Hub preview of the staging bot. `ai_playground_test` does not play editorial answers.

**Steps that would get lost.** If a change leaves steps nothing leads to, the tool refuses and names them. Link them elsewhere, or tell the user which steps would be deleted and pass `removeUnreachable: true` once they agree.

**Changelog.** Works as for forms: every write stores a version (comment `MCP: …`), `topic_changelog` lists the versions and shows one with `entryId`, `topic_restore` brings one back on staging. Read the version and tell the user what will change before you restore. The topic's status stays as it is.

**Limits.**
- Creating, deleting, renaming and activating topics, the description and the conversion measurement stay in the Hub. They have no staging copy and take effect on live at once.
- A topic that measures conversions (`measurement: "conversion"`) ends with `end`; it has no feedback question.
- A bot with several channels can hold one copy of a topic per channel. Pass `channelId` to edit another channel's copy. "No own copy" means the copy has to be created for that channel in the Hub first.

## Building a sales demo — "Erstelle mir die Demo für XY"

When the user asks for a demo for a company or website, follow **[references/demo-flow.md](references/demo-flow.md)** end to end. Read it before the first tool call. The flow takes you from a company name to a finished demo bot plus a briefing for the presenter:

1. Pin down website and use case, and ask with concrete proposals if either is missing.
2. Research the company and website: offer, tone, du/Sie, CI colours, logo URL, source pages.
3. Set the channel use case, markdown, persona, communication rules and multi-language mode, and write greeting and standard texts in the company's voice.
4. Configure the widget in the company's CI and set the logo as avatar.
5. Derive typical user requests and build the knowledge, templates and integrations to answer them. A demo is a showcase: aim for at least one integration (ask if no obvious one exists), prefer a card slider for anything list-shaped, and put the best tested questions into the greeting as quick replies.
6. Test every request in the playground.
7. Hand over a short briefing: what was built, which questions to show, and the known limits.

Demos are only built on bots with stage `demo` (admin login) or `onboarding` (owner/editor login). That is the same gate that makes the widget and channel settings writable.

## Designing good agents

- **Check `ai_agent_list` before creating.** Overlapping or duplicate agents are a main cause of misclassification — extend an existing agent before creating a similar new one.
- Agents may cover a broader topic area (modern classification handles multiple related intentions within one agent well) — but agents should stay clearly distinct **from each other**.
- **Don't create an agent for everything.** General FAQs and static information belong in the central knowledge base as documents (`knowledgebase_create`, scoped to the fallback agent) and are answered without a dedicated agent. Create a specialised agent when you need custom instructions, dedicated resources, or AI actions (processes, real-time data).
- **Every agent needs retrievable knowledge — a pure action agent does not work.** When the retrieval step returns nothing at all, the pipeline only falls back to web-search and CSV-search actions; a webhook action does not qualify, so it stops at the no-knowledge fallback (error code 101) before the action can run. One knowledge article describing what the agent can do for the user is enough to clear that gate. (This is a different gate from the later "was the knowledge useful" check, which the intent-level `ignoreKnowledgeCheck` setting disables and which an executed action satisfies anyway — so seeing `ignoreKnowledgeCheck: true` in a playground response does not mean the first gate is off.)

## Where knowledge goes

Three kinds of knowledge live in a bot, and picking the wrong one is not cosmetic: it decides who owns the content and whether your edits survive.

**Documents — `knowledgebase_create`.** Markdown you write, stored in moinAI, the same object the Hub shows under Knowledge > Documents. This is the default for any new knowledge that is not a website or a PDF: FAQ answers, policies, product facts, the one article that tells an action agent what it can do for the user. Documents count against the character quota only, not against the resource-count quota.

**Website and PDF resources — `ai_resource_add`.** For content that already lives under a URL and should stay tied to it. The resource is scraped and re-scraped from the source, so the source stays the single place the content is maintained.

**External articles — readable, but not yours to write.** `EXTERNAL` articles are content that lives in a *foreign* system (helpdesk, CMS, PIM) and is pushed into the bot through the public Article API. MCP does not create them, and it should not repair them: an edit through `knowledgebase_update` holds only until the next sync overwrites it. `knowledgebase_retrieve` returns them next to documents, marked `type: "EXTERNAL"` — when their content is wrong, say that the fix belongs in the source system instead of patching it here.

**Scope every document with `activeOn`.** A document created without `activeOn` is connected to no agent at all: it exists, it counts against the quota, and no answer can ever retrieve it. Pass agent and channel explicitly — both are plain identifiers from `ai_agent_list`:

```json
{
  "title": "Weather information",
  "body": "We can tell you the weather forecast for our location for any day within the next two weeks.",
  "activeOn": [{ "agent": "faq_wetter", "channel": "nZdovv0h" }]
}
```

`[{ "agent": "default", "channel": "default" }]` resolves to the bot's fallback agent on the first channel — the right scoping for general FAQ content that no specialised agent owns. On `knowledgebase_update`, `activeOn` replaces the whole list, so send it complete. Known quirk: the response may echo `channel: "null"` for the first channel even though the scoping applied — that is how the first channel is stored; verify with `knowledgebase_retrieve` rather than reading it as an error.

## Standard workflow: new agent end-to-end

1. `ai_agent_create` — displayName, description (drives agent selection!), 3–5 typical user queries as samples.
2. **The new agent is DEACTIVATED.** Activate it for testing: `ai_agent_set_status` with `status: "staging"`.
3. Attach knowledge — `ai_resource_add` for a webpage/PDF URL, `knowledgebase_create` for a document you write yourself (see "Where knowledge goes"). Prefer targeted pages over whole websites: a clean, focused data basis beats volume — irrelevant or duplicate content degrades answers. Indexing is asynchronous: the resource starts as `QUEUED`; poll `ai_agent_resources` until it is `TRAINED` before testing. If it ends up `FAILED`, the usual causes are scanned/password-protected PDFs, a blocked scraper, or JavaScript-rendered pages.
4. Control what gets scraped with `scrapeOptions` (Firecrawl parameters, on `ai_resource_add` or later via `ai_resource_update`, which re-scrapes):
   - `onlyMainContent: true` — strip navigation, headers, footers, sidebars (good default for content pages)
   - `excludeTags: ['nav', '.cookie-banner', '#comments']` / `includeTags: ['article', '.faq']` — CSS selectors to cut noise or scope precisely; when answers contain menu/footer text, this is the fix
   - `waitFor: 3000` — wait for JavaScript-rendered content before scraping; the fix when a page scrapes empty/incomplete
   - `actions: [...]` — browser interactions executed in order before scraping, for pages that need JS interaction: `{"type":"wait","milliseconds":2000}`, `{"type":"click","selector":"#load-more"}`, `{"type":"scroll","direction":"down"}`, `{"type":"write","text":"..."}`, `{"type":"press","key":"Enter"}`, `{"type":"executeJavascript","script":"..."}` — e.g. click "load more"/accordion elements so hidden content ends up in the knowledge
   - `headers: {...}` — custom HTTP headers for cookie- or auth-protected pages; `mobile: true` emulates a mobile device
   - Other Firecrawl scrape parameters (see docs.firecrawl.dev) are passed through (`formats` is reserved by the pipeline). Resource-level options override the bot-wide scraping defaults.
5. `ai_playground_test` — send a realistic user message. Check `classification` (was the right agent selected?) and `answer.text`.
6. Iterate (see "Tuning" below).
7. When everything works: tell the user the agent is ready and that they can publish it via the content deployment in the moinAI Hub — MCP cannot go live.

## Standard workflow: webhook AI action

1. `webhook_create` — HTTPS URL and method (only GET/POST are executed at runtime!), optional headers/auth. Three fields decide whether it works:
   - **Templates.** URL, headers and body support Handlebars, resolved from the conversation context **by plain name**: a context `user_email` is `{{user_email}}`, not `{{ctx.user_email}}`.
   - **`sendBodyOption`** defaults to `'default'`, which sends moinAI's standard payload (`uniqueUserId` plus every `user_*` context). Use `'none'` for GET endpoints, and `'custom'` **together with** `data` to send your own JSON — passing `data` while the mode stays `'default'` silently discards it.
   - **`ctx_name`** names the context the response is stored in (default `webhook_response`). A failed call sets `webhook_error` instead.
2. `webhook_test` — verify the endpoint is reachable. **A pass here proves less than it looks:** the test fires the *stored* configuration, so Handlebars placeholders go out literally, unresolved. An endpoint that accepts `{{location}}` as a real value answers HTTP 200 with nonsense. Only `ai_playground_test` exercises the template path.
3. `ai_action_add_webhook` — attach to an agent. `webhookId` is the webhook *key* from `webhook_list` (e.g. `webhook_push_1739357841113`), not an object id. The `parameters` you declare (name/type/paramDescription) are filled by the LLM **from the conversation text only** — see the next point. `description` tells the LLM when to use the action — write it like a tool description. `instruction_after` tells it what to do with the result — use it whenever the response is machine-shaped (codes, arrays, ids).
4. `ai_playground_test` — confirm in the response that the action executed and the answer uses its data. Pass `context: [{name, value}]` to preset conversation context variables; this is the only way to test a webhook whose URL depends on them.
5. When confirmed, hand over to the user: publishing to live happens via the Hub deployment.

**The LLM cannot read conversation context variables.** Neither parameter filling nor answer generation sees them. Writing "if no city is given, use the context `user_city`" into a `paramDescription` looks reasonable and fails silently — the parameter arrives empty, and the answer says "at your location" without ever knowing the location. Contexts reach a webhook through exactly one path: Handlebars in the URL, headers or body. There is no second one.

Note the asymmetry that makes this confusing: the **action's response is visible** to the LLM — that is what `instruction_after` operates on — while the **stored context is not**. Data flows page → context → Handlebars → webhook → response → LLM, and never sideways from the context into the prompt.

Because of that, "value from the conversation" and "value from the page context" are **two separate actions** on the same agent, not one action with a fallback: one declares an LLM parameter, the other declares none and puts `{{context_name}}` in the URL. The LLM picks between them reliably from their `description`.

**Action rounds: one by default, up to three on request.** By default one round of action calls runs per answer; afterwards the actions are no longer offered to the model. moinAI can raise this per bot to **2 or 3 rounds** (bot setting `settings.kb.maxActionIterations`, read from the live bot, so it applies to staging and the playground as well). It is not settable through MCP; when a use case needs it, ask the user to have it raised by moinAI. Each round executes the requested actions and generates a follow-up answer, so a later round can use the result of an earlier one: geocode a place name, then fetch departures or weather for the returned coordinates.

Design for the number of rounds the bot actually has:

- **One round (default):** every action must be one self-sufficient HTTP call. An `instruction_after` such as "now run the geocoding result through the weather action" cannot work: the model keeps asking for a call it can no longer reach, which shows up as duplicated or repeating messages and a playground timeout rather than as an error. Close it explicitly in `instruction_after`: "this response is the final information; call_actions MUST be an empty list."
- **Two or three rounds:** keep the chain as short as the use case allows, since every round adds an LLM roundtrip plus the webhook latency. **Resolve all inputs of the next step in the same round**: geocode start *and* destination together, not one after the other, otherwise the last round is used up before the main call. Give the resolving action an `instruction_after` like "immediately call the next action with these values, do not ask the user to confirm", and the final action the empty-call_actions rule above.
- Test the full chain in `ai_playground_test`: the response must show every round's action executing, and the answer must use the final result.

### Worked example: weather forecast for the visit day

Open-Meteo is public and needs no API key, which makes it a good first action for a tourism or leisure bot — "is Saturday a good day to come?" becomes answerable. The location is fixed (the customer's own site), only the date comes from the conversation.

**Choose an API you can narrow down.** The whole webhook response is stored in the context and goes into the LLM prompt, so payload size is a running token cost and a source of distraction. The `daily=` field selection below returns well under a kilobyte; a weather endpoint that dumps everything returns tens of kilobytes for the same one-sentence answer. Prefer an API that lets you name the fields you want, and name them — then check the reduced set still covers what the agent promises. A trimmed weather payload that drops precipitation probability is small and cheap and can no longer answer "will it rain on Saturday?", which is the question people actually ask.

**0. Give the agent knowledge.** One `knowledgebase_create` article like "We can tell you the weather forecast for our location for any day within the next two weeks" is enough — without any retrievable knowledge the agent stops at the no-knowledge fallback and the action never runs. Scope it to the agent with `activeOn`:

```json
{
  "title": "Weather information",
  "body": "We can tell you the weather forecast for our location for any day within the next two weeks.",
  "activeOn": [{ "agent": "faq_wetter", "channel": "nZdovv0h" }]
}
```

Both fields are plain identifiers (`ai_agent_list` has them); the defaults are the literal strings `default`/`default`. Known quirk: the response may echo `channel: "null"` even though the scoping applies — verify with `knowledgebase_retrieve` rather than trusting the echo.

**1. `webhook_create`**

```json
{
  "displayName": "Weather forecast for our location",
  "url": "https://api.open-meteo.com/v1/forecast?latitude=53.55&longitude=9.99&daily=weather_code,temperature_2m_max,precipitation_probability_max&timezone=Europe%2FBerlin&start_date={{forecast_date}}&end_date={{forecast_date}}",
  "method": "get",
  "sendBodyOption": "none",
  "ctx_name": "weather_forecast"
}
```

`sendBodyOption: "none"` matters here — the default would attach moinAI's payload to a GET request.

A date range in the URL keeps the LLM parameter visible, which is the point of this example. In production `forecast_days=7` plus "`daily.time[0]` is today, `[1]` tomorrow" in `instruction_after` is sturdier: one call covers the whole window, and a date outside the supported range cannot break the URL.

**2. `webhook_test`** — a failure here is a connectivity or URL problem. A pass says nothing about `{{forecast_date}}`, which is still unresolved at this point.

**3. `ai_action_add_webhook`**

```json
{
  "intentId": "<agent id from ai_agent_list>",
  "webhookId": "webhook_push_...",
  "name": "Weather on the visit day",
  "description": "Fetches the weather forecast for our location on a specific day. Use it when the user asks about the weather, conditions, or whether a day is suitable for a visit.",
  "parameters": [
    {
      "name": "forecast_date",
      "type": "string",
      "paramDescription": "Date in YYYY-MM-DD format. Derive it from the question ('on Saturday' -> the date of the coming Saturday). Only up to 16 days ahead is available."
    }
  ],
  "instruction_after": "The response contains daily.weather_code (WMO code), daily.temperature_2m_max in °C and daily.precipitation_probability_max in percent. Turn that into one plain-language sentence with a short visit recommendation. Never mention the raw code."
}
```

**4. `ai_playground_test`** — "Wie wird das Wetter am Samstag bei euch?" The response must show the action executed, and the answer must read as a forecast rather than as raw JSON.

### Passing page data into the webhook

Contexts the website sets through the widget are Handlebars variables like any other, which is how the fixed coordinates above become dynamic. The page asks for the visitor's position and hands it to the widget:

```js
navigator.geolocation.getCurrentPosition((pos) => {
  window.moin.addContext({
    user_latitude: pos.coords.latitude.toFixed(2),
    user_longitude: pos.coords.longitude.toFixed(2),
  });
});
```

This becomes a **second webhook and a second action** on the same agent — no LLM parameter, the coordinates come straight from the context:

```json
{
  "displayName": "Weather forecast at the visitor's position",
  "url": "https://api.open-meteo.com/v1/forecast?latitude={{user_latitude}}&longitude={{user_longitude}}&daily=weather_code,temperature_2m_max,precipitation_probability_max&timezone=Europe%2FBerlin",
  "method": "get",
  "sendBodyOption": "none",
  "ctx_name": "weather_forecast_visitor"
}
```

Its action declares `parameters: []` and a `description` that separates it from the first one — "use this when the user asks about the weather where *they* are, not at our location". The LLM picks between the two from those descriptions.

Test it with `ai_playground_test` and `context: [{"name": "user_latitude", "value": "48.14"}, {"name": "user_longitude", "value": "11.58"}]`. Without the `context` parameter you are not testing this action at all.

Three things to get right:

- **An empty placeholder produces a valid URL, not an error.** If the visitor declines the permission prompt the contexts are never set, `{{user_latitude}}` resolves to an empty string, and many APIs happily answer something — geo-IP services fall back to the *server's* location, and the bot then reports the weather in a datacentre with full confidence. No exception, no `webhook_error`. Note that this is quieter than a broken template: an *unresolved* `{{…}}` reaches the API as a literal and usually earns a 4xx, while an *empty* value often earns a 200. Open-Meteo answers HTTP 200 with a zero-byte body when the coordinates are empty. **The reliable guard is `instruction_after`**: have it compare the location echoed in the response against what the user asked for, and refuse to answer on a mismatch or an empty response. Do not rely on the endpoint to complain.
- Keep the site's own coordinates as a fallback: set them via `addContext` on page load and overwrite them only once the real position is known.
- The `user_` prefix is not cosmetic: `sendBodyOption: 'default'` ships exactly `uniqueUserId` and the `user_*` contexts, so a context named `latitude` would be missing from the default payload.

### When the user names the place

The third case — the user says "how is the weather in Kaltenkirchen?" — is the hardest, because Open-Meteo takes coordinates and not names.

**Never let the model estimate coordinates.** GPS positions, postcodes, stop ids, opening states and similar machine values must come from an interface, never from the model's memory. A model filling `latitude`/`longitude` itself gets well-known towns roughly right and fails silently on everything else: small streets end up hundreds of metres or several kilometres off, and the answer still sounds certain. Do not declare coordinates as LLM parameters for the user to fill indirectly.

Instead, resolve the name through a geocoding action and use its result:

- **Two action rounds** (see "Action rounds" above): a geocoding action first, e.g. Open-Meteo's own keyless `https://geocoding-api.open-meteo.com/v1/search?name={{place_name}}&count=3&language=de` (under 2 KB), then the weather action with the coordinates from its response. This is the clean solution; have moinAI raise the bot to 2 rounds for it.
- **Coordinates from the page** via `addContext` (the second case above), when the question is about the visitor's own position.
- **With only one round and no context:** ask the user for a more precise location, or answer for the fixed location of the business. Do not fall back to letting the model guess.

The geocoder makes **ambiguity** visible instead of hiding it. "Springfield" returns several places in different states and countries; the geocoding action's `instruction_after` should then ask which one is meant instead of picking the first. Have the final answer name place, region and country, so a wrong match is visible to the user. Test both ends: a clearly known place and a deliberately ambiguous one.

## Widget JS API

Questions about controlling the website widget from the page — embedding it, feeding data in via `addContext`, available methods and events — are not covered by the MCP tools (the widget's design and texts are: see "Website widget" above). The public documentation at https://dev.moin.ai/wdocs/api/api.html is the source of truth. Read that page before answering instead of guessing method names.

## Links in answers

A link in an answer is only useful if the visitor can click it. What is clickable depends on the channel's markdown mode:

| Markdown | What the widget does with a link in the answer text |
|---|---|
| **on** | Only markdown links `[Text](https://…)` are clickable. A bare `https://…` stays **plain, unclickable text**; the renderer deliberately does not auto-link. |
| **off** | Every URL in the text is replaced by a footnote number `[1]` and appended as a button titled `[1] https://…`. It is clickable, but reads like a raw URL. |

So the rule for every agent: **links are either markdown links with a meaningful text, or buttons — never bare URLs.**

- **A call to action** ("Zum Ticketshop", "Termin buchen", "Zum Produkt") is best a **button**: give the answer template or the instruction a button with a short title and the URL. Product and event lists come as card sliders with a button per card anyway.
- **A link inside running text** (a source, a details page) is a markdown link with a descriptive text: `[Öffnungszeiten aller Standorte](https://…)`, not `hier` and not the URL itself.
- **Links from an action response** are worded in that action's `instruction_after`: "Give the booking link as a button titled 'Jetzt buchen', never print the raw URL."
- For answers from knowledge, set it with `ai_feedback_answer` for the answer type that shows bare links. On a narrow agent whose answers always carry links, the agent instructions are the right place.

**Check it in the playground**: look at `answers[].text` and `answers[].buttons`. A bare `https://` in the text with markdown on is a finding, as is a button whose title is a URL.

## Tuning loop

After each `ai_playground_test`, route the problem to the right tool — they are not interchangeable:

| Symptom | Fix |
|---|---|
| Wrong agent selected | `ai_feedback_intent` |
| Facts missing, wrong, or outdated | knowledge — `knowledgebase_create/update` (documents) / `ai_resource_add` / `ai_resource_update` (URLs) |
| Facts correct, answer badly shaped | `ai_feedback_answer` |
| Agent misbehaves on *every* question it handles | `ai_agent_set_instructions` |

**Wrong agent selected** → `ai_feedback_intent` with the message, the correct agent, and `feedback: true` (or `false` for the wrongly chosen one). This trains the classification index.

**Content problem — always fix the source, never the prompt.** Anything the bot states as fact (prices, dates, opening hours, product names, conditions) comes from knowledge, and that is the only place to fix it:

- Content missing → `knowledgebase_create` for knowledge you write yourself, `ai_resource_add` when it already exists under a URL
- Page changed / index stale → `ai_resource_update` re-scrapes and re-indexes the resource
- Page scraped incompletely (JS-rendered tables, accordions) → `ai_resource_update` with `scrapeOptions` (`waitFor`, `actions`, `includeTags`)

Never write the correct facts into instructions or into feedback as a shortcut. That creates a second, invisible copy of the data that nobody maintains and that silently goes stale — and it hides the actual gap instead of closing it.

**Answer shaping** → `ai_feedback_answer` with the `ragProtocol._id` from the playground response and a short correction (max 500 chars). This is the tool when the facts are right but the answer is incomplete, unstructured, too long, or misses an aspect — **including how this type of answer should be presented** ("list the tariffs as a markdown table, one row per tariff"). It applies to similar questions via the retrieval index, so it stays scoped to the topic it was given for. Don't restate the facts themselves here.

**Instructions — last resort, and only for the whole agent.** `ai_agent_get_instructions` → `ai_agent_set_instructions` affects *every* answer the agent produces. Two checks before writing anything there:

1. Is it a rule, not content? Nothing with a number, price, date, or name that could change belongs in instructions.
2. Does it hold for every question this agent handles? On a broad agent (general FAQ) a topic-specific rule bleeds into unrelated answers — use `ai_feedback_answer` instead. The same rule is legitimate on a narrow agent whose entire scope is that topic (e.g. a dedicated pricing agent: "always answer with the tariff table").

**On an agent with AI actions, instructions can veto an action.** They do not only shape the answer, they compete with the action `description`s for the tool choice. A rule like "if the place is unclear, ask instead of guessing" made the bot reply "you did not give me a place" to *"will it be warm at my place on Saturday?"* — with the visitor's location sitting in the context and a location action attached that would have answered it. The same agent still handled "is it raining here today?" correctly; only the combination with a target day tripped it. After every instruction change, re-test **all** actions of the agent, not just the question the instruction was written for.

Tone and style are governed by the **channel's** persona and communication rules, not by the agent — don't restate them in agent instructions. When the complaint is really about how the bot sounds, the fix is `channel_update` (on onboarding/demo bots) or a Hub change, not an instruction.

Test staging by default. `ai_playground_test` with `staging: false` tests the production state — useful to compare before/after a deploy.

## Gotchas

- `ai_playground_test` executes real LLM calls and REALLY fires attached webhooks. It never touches live customer conversations, but the outbound calls are real.
- `ai_playground_test` can run into an MCP timeout when an action is slow or the model loops on one. A timeout is not by itself a sign of a broken configuration — retry once, and only start debugging the action if it repeats.
- **Error code 101 ("No knowledge found" / no similar documents) is often the CORRECT outcome, not a bug.** When a test message asks something the bot has no knowledge about — or deliberately should not answer — the bot is SUPPOSED to hit its no-knowledge/not-understood fallback, and that is exactly what code 101 represents. Only treat it as a problem if the topic **should** be covered (then attach the missing knowledge); do not "fix" it by adding out-of-scope content.
- Playground responses omit retrieved knowledge by default to stay small; pass `includeKnowledge: true` when debugging retrieval.
- Conversation history uses roles `user`/`bot` (oldest first) and influences both agent selection and the answer.
- `ai_agent_list` shows per-channel `state`: `success` = live, `warning` = staging only, `error` = deactivated. Check this first when an agent is "not working".
- Webhook credentials (Basic Auth passwords) are write-only: they are stored but always redacted in responses.
- If a tool returns 403 "MCP access is not enabled", the connection runs on a deprecated API key that lacks the MCP toggle in the Hub under API settings — see "When the tools are missing" above.
- If only read tools (list/get/search, playground) appear in the tool list, the connection is scoped **read-only**: on a Hub login the grant covers `mcp:read` only — reconnecting and granting `mcp:write` on the consent page lifts it; on a deprecated API key the key itself needs the "Read & write" access level (Hub → API settings).
- **`channel_update` / `widget_update` / `widget_set_avatar` answering "… has the stage …" is the live-settings gate, not a bug.** These settings take effect in production immediately, so they are only writable on stage `onboarding` (admin logins: `demo`). Report it, give the user the exact change for the Hub, and continue with the staged tools — never retry, never offer to change the stage.
- **`basic_cx_update` answering "has no own copy on this channel yet"**: the element still uses the default channel's content. Saving would overwrite the default channel, so the user has to open the element for that channel in the Hub once.
- **A write tool that answers "… is not a demo bot" is a permission boundary, not a bug.** A connection authenticated with a moinAI Hub *admin* login may only change bots whose stage is `demo` — every customer bot is read-only for it, while the write tools stay listed either way. `bot_get` reports the stage, `bot_list` marks the writable bots with `demo: true`. Report the boundary and carry on read-only; never retry the call, and never offer to change the bot's stage yourself.

## Further reading

The moinAI helpcenter (https://helpcenter.moin.ai, German; English under `/en/`) is the reference for how features behave in the Hub. The MCP server has its own article there: https://helpcenter.moin.ai/moinai-mcp-server.
