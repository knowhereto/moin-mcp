# Cards with your own layout — answer templates of type `a2ui`

Read this before you create or change an answer template with `type: "a2ui"`. It covers when a card fits, the layout format, every component with its properties, and three complete examples.

**Check first that the server supports it.** The input schema of `ai_template_create` must list `a2ui` as a `type`. If it does not, this server cannot do it yet: say so and use a slider, buttons or text instead.

## Does a card fit?

| The answer is… | Use |
|---|---|
| A few values that belong together: weather, order status, opening hours, a price, a contact, key figures | A card (`a2ui`) |
| Several products or events with image, title, text and link | The slider (`type: "cards"`), see SKILL.md. Use a card only when the slider cannot show what is needed |
| Missing one to three values that the agent needs to answer, such as a day or an order number | A card with inputs |
| A process: booking, request, registration, anything a team has to receive | A form (Bot Form), never a card. What a user enters in a card only goes back to the agent, and nobody is notified |
| An explanation or a single fact | Text, no template |

Cards appear in the website widget and in API channels. On every other channel the agent answers in text as if the template did not exist. A template belongs to one agent and one channel. `imageDisplayMode` and `imageSource` only apply to sliders.

## Where the values come from

The layout is fixed. Only the values change with each answer, and `fillMode` decides who delivers them:

- **`fillMode: "llm"`** (default): the agent fills in the values from its knowledge or from action results. `a2ui.data` describes every value. The agent knows the current date and time, so "open today" or "next Monday" work when the source has the facts.
- **`fillMode: "action"`**: the response of an AI action goes straight into the card, and the agent only writes the text above it. Prefer this for prices, stock, status and other values that must be exact. Set `actionBinding.actionId` to the id of the action on this agent, as `ai_agent_list` shows it under `ragActions` (not the `webhookId`), and `actionBinding.source` to the path inside the response (`"data.order"`), or leave `source` out for the whole response. Leave out `a2ui.data`. All paths in the layout start at `source`. If the source is a list, it is available as `/items`. Values are shown exactly as the API sends them: fixed text such as a currency can go around them with `formatString`, but nothing is rounded, reformatted or translated.

A card needs a source for its values. Without an action or knowledge that delivers live data, a weather or status card stays empty and only the text is sent. Build and test the action first.

## The parts of the template

| Field | What goes in |
|---|---|
| `instruction` | **When** to use it, as the question a user asks: "Use this for questions about the weather in a place." Do not describe the card |
| `answer.text` | Instruction for the sentence above the card. `""` lets the agent word it |
| `a2ui.components` | The layout: a flat list of components, one of them with the id `root` |
| `a2ui.data` | For `llm` only: the values to deliver, each with a **description, never a sample value** ("current temperature in degrees Celsius, number only"). Every path in the layout must exist here. A list has exactly one entry, which describes all of its entries. `{}` for a card with inputs that shows no values |
| `a2ui.example` | Sample values in the same structure, only for the preview in the Hub. Always add it so that the user can see the card there |
| `a2ui.description` | What the card shows, in plain words. The Hub uses it for later changes |

`ai_template_update` replaces `a2ui` as a whole: read the template with `ai_template_list`, change it, and send the complete object back.

Write all fixed texts in the main language of the channel. They are translated automatically when a conversation runs in another language. Values from an action are shown as delivered.

## Layout format

- Every component has a unique `id` and its type in `component`. Use a `Card` as `root`, or a horizontal `List` that repeats a `Card` for several cards to swipe through.
- `child` is one id. `children` is a list of ids, or `{"path": "/days", "componentId": "day"}` to repeat a component for every entry of a list.
- A value: `{"@path": "/city"}`. Inside a repeated component the path is relative, without the slash: `{"@path": "name"}`.
- Text and values mixed: `{"@call": "formatString", "args": {"value": "${/temperature} °C"}}`. Only paths inside `${}`, no functions or calculations.
- `Text` supports `**bold**` and the headings `#` to `###`. Use `###` for the title of the card and `#` only for one short value that stands out.
- A component whose value is missing is hidden, and so is a text in which one of its values is missing. So do not join independent values in one text.
- Limits: 100 components, 10 levels, 10 entries per list, 31 points per chart, 1,000 characters per value.

## Components

All of them also take `weight` (inside a `Row`: take the remaining width) and `@accessibility: {"label": …}`. "Bindable" means a fixed value or a binding; everything else is fixed.

| Component | Required | Optional |
|---|---|---|
| `Card` | `child` | backgrounds, see below |
| `Row`, `Column` | `children` | `align`: start, center, end, stretch · `justify`: start, center, end, spaceBetween, spaceAround, spaceEvenly · backgrounds |
| `List` | `children` | `direction`: vertical, horizontal · `align` as in `Row` |
| `Grid` | `children` | `columns`: 2 or 3 |
| `Tabs` | `tabs`: 2–5 × `{title, child}`, titles bindable | The number of tabs is fixed |
| `Accordion` | `sections`: 1–10 × `{title, child}`, titles bindable | For one section per entry of a list, repeat an `Accordion` with a single section |
| `Text` | `text` (bindable) | `variant`: body, caption |
| `Icon` | `name` (bindable) | `size`: medium, large |
| `Image` | `url` (bindable, https) | `description` (bindable) · `fit`: contain, cover · `variant`: icon, avatar, smallFeature, mediumFeature, largeFeature, header |
| `Divider` | | `axis`: horizontal, vertical |
| `Badge` | `text` (bindable) | `tone` (bindable): neutral, info, success, warning, error |
| `Progress` | `value` (bindable) | `max` (bindable, default 100) · `variant`: bar, steps |
| `Rating` | `value` (bindable) | `max` (default 5) |
| `Chart` | `points`: `{"path": "/<list>", "value": "<number field>", "label": "<field>"}` | `variant`: line, bar · `unit` (max. 10 characters) · `description` (bindable) |
| `Table` | `rows`: `{"path": "/<list>"}` · `columns`: 2–4 × `{title, value: "<field>", align: start or end}`, titles bindable | A header or row cannot be colored; color the `Row` or `Card` around it |
| `Timeline` | `entries`: `{"path": "/<list>", "title": "<field>", "text": "<field>", "state": "<field>"}`, `text` and `state` can be left out | The state field holds done, current or open |
| `Button` | `child` (id of a `Text`) · `action` | `variant`: default, primary, borderless |
| `TextField` | `label` · `value` | `variant`: shortText, number · `min`, `max` (number only) · `autocomplete`: email, tel, postal-code · `hint` (bindable) · `required` |
| `ChoicePicker` | `label` · `value` · `options`: 1–30 × `{label, value}` | `variant`: mutuallyExclusive, multipleSelection · `displayStyle`: checkbox, chips · `hint` (bindable) · `required` |
| `DateTimeInput` | `label` · `value` · `enableDate` or `enableTime` | `min`, `max`: `"today"`, `"2027-01-31"` or `"09:30"` · `hint` (bindable) · `required` |

**Icon names:** sunny, partlyCloudy, cloudy, rainy, snowy, thunderstorm, fog, wind, info, check, warning, error, calendarToday, schedule, locationOn, phone, mail, person, shoppingCart, payment, package, localShipping, star, home, arrowUp, arrowDown, arrowLeft, arrowRight, arrowUpRight, arrowDownRight, trendingUp, trendingDown, parking, flight, car, bus, train, bike, euro, download, openInNew. A bound icon, tone or state only works with a name from its list. In `llm` mode the agent is told the allowed names; an action has to deliver exactly these.

**Backgrounds** on `Card`, `Row` and `Column`:
- `background` is a color (`"#0f3d7a"`) or a list of two or three for a gradient, with `gradientDirection`: vertical, horizontal, diagonal. The colors of a gradient must be all dark or all light. The text turns black or white by itself.
- `backgroundImage` (bindable, https) puts a picture behind the content, with white text on top.

**Link button:** `"action": {"functionCall": {"@call": "openUrl", "args": {"url": {"@path": "/url"}}}}`. Links are https, http, mailto or tel.

There are no pie charts, maps, videos, SVGs, HTML or CSS. Animations are built in and cannot be set.

## Cards with inputs

- At most **three** inputs, one below the other in a `Column`, never inside `Tabs`, `Accordion` or a repeated component.
- Each input stores its value under its own name: `"value": {"@path": "/form/<name>"}`. These paths do not belong in `data`.
- `label` and `options` are fixed texts. Mark a value as `required` when the agent cannot answer without it.
- Exactly one button sends them, below the last input: `"action": {"event": {"name": "submit"}}`.
- The agent receives the entries and goes on with the answer. It needs knowledge or an action for that; an action takes the values as parameters like any other value from the conversation.
- Never ask for passwords, payment data or files.

## Design

- The card is about **280 pixels** wide. At most four short columns in a `Row`, three in a `Grid` only for values of a few characters.
- One topic per card. The most important value comes first and is the largest.
- `Grid` for key figures, `Table` to compare entries by the same values, `Timeline` for steps with a name or time, `Progress` when only the number of steps matters, `Accordion` for long texts of which a user needs one.
- Use colors when the user asks for them or when they carry meaning, and take them from the brand. A neutral card always works.
- **Accessibility:** every `Image` gets a `description`. An `Icon`, `Progress`, `Rating` or `Chart` whose meaning is not in a text next to it gets `@accessibility`. Never let a color or an icon be the only carrier of information.
- Only use fixed URLs the user gave you. Never invent an image or a link; bind it to a value instead.

## Example 1: weather (`llm`)

For an agent with a weather action. The agent translates the response into these values.

```json
{
  "intentId": "faq_wetter",
  "name": "Wetterkarte",
  "type": "a2ui",
  "instruction": "Nutze diese Vorlage bei Fragen zum Wetter an einem Ort.",
  "answer": { "text": "Das aktuelle Wetter in einem Satz." },
  "a2ui": {
    "description": "Ort, Temperatur und Icon, darunter die nächsten drei Tage",
    "components": [
      { "id": "root", "component": "Card", "child": "content", "background": ["#0f3d7a", "#1f62b5"], "gradientDirection": "diagonal" },
      { "id": "content", "component": "Column", "children": ["now", "days"] },
      { "id": "now", "component": "Row", "align": "center", "justify": "spaceBetween", "children": ["info", "icon"] },
      { "id": "info", "component": "Column", "children": ["city", "temperature", "condition"] },
      { "id": "city", "component": "Text", "text": { "@path": "/city" } },
      { "id": "temperature", "component": "Text", "text": { "@call": "formatString", "args": { "value": "# ${/temperature} °C" } } },
      { "id": "condition", "component": "Text", "text": { "@path": "/condition" }, "variant": "caption" },
      { "id": "icon", "component": "Icon", "name": { "@path": "/icon" }, "size": "large" },
      { "id": "days", "component": "Row", "children": { "path": "/days", "componentId": "day" } },
      { "id": "day", "component": "Column", "align": "center", "weight": 1, "children": ["dayName", "dayIcon", "dayHigh"] },
      { "id": "dayName", "component": "Text", "text": { "@path": "name" }, "variant": "caption" },
      { "id": "dayIcon", "component": "Icon", "name": { "@path": "icon" }, "@accessibility": { "label": { "@path": "condition" } } },
      { "id": "dayHigh", "component": "Text", "text": { "@call": "formatString", "args": { "value": "${high}°" } } }
    ],
    "data": {
      "city": "Name des Ortes",
      "temperature": "aktuelle Temperatur in Grad Celsius, nur die Zahl",
      "condition": "Wetterlage in höchstens drei Worten",
      "icon": "Symbol passend zur Wetterlage",
      "days": [{
        "name": "Wochentag, abgekürzt",
        "icon": "Symbol passend zur Wetterlage",
        "condition": "Wetterlage in höchstens drei Worten",
        "high": "Höchsttemperatur in Grad Celsius, nur die Zahl"
      }]
    },
    "example": {
      "city": "Hamburg", "temperature": 4, "condition": "Leicht bewölkt", "icon": "partlyCloudy",
      "days": [
        { "name": "Di", "icon": "rainy", "condition": "Regen", "high": 7 },
        { "name": "Mi", "icon": "cloudy", "condition": "Bewölkt", "high": 5 },
        { "name": "Do", "icon": "snowy", "condition": "Schnee", "high": 1 }
      ]
    }
  }
}
```

## Example 2: order status (`action`)

The bound action returns `{"data": {"order": {"number": …, "status": …, "tone": …, "steps": […], "trackingUrl": …}}}`. `tone` and `state` have to arrive with the allowed names. If the API uses its own codes, use `llm` instead so that the agent maps them.

```json
{
  "intentId": "faq_bestellung",
  "name": "Bestellstatus",
  "type": "a2ui",
  "instruction": "Nutze diese Vorlage bei Fragen zum Status einer Bestellung.",
  "fillMode": "action",
  "actionBinding": { "actionId": "<action id from ai_agent_list, ragActions>", "source": "data.order" },
  "answer": { "text": "Der Status der Bestellung in einem Satz." },
  "a2ui": {
    "description": "Bestellnummer, Status, Verlauf der Lieferung und Link zur Sendungsverfolgung",
    "components": [
      { "id": "root", "component": "Card", "child": "content" },
      { "id": "content", "component": "Column", "children": ["head", "steps", "track"] },
      { "id": "head", "component": "Row", "align": "center", "justify": "spaceBetween", "children": ["title", "status"] },
      { "id": "title", "component": "Text", "text": { "@call": "formatString", "args": { "value": "### Bestellung ${/number}" } } },
      { "id": "status", "component": "Badge", "text": { "@path": "/status" }, "tone": { "@path": "/tone" } },
      { "id": "steps", "component": "Timeline", "entries": { "path": "/steps", "title": "name", "text": "time", "state": "state" } },
      { "id": "track", "component": "Button", "child": "trackLabel", "variant": "primary", "action": { "functionCall": { "@call": "openUrl", "args": { "url": { "@path": "/trackingUrl" } } } } },
      { "id": "trackLabel", "component": "Text", "text": "Sendung verfolgen" }
    ],
    "example": {
      "number": "10042", "status": "Unterwegs", "tone": "info", "trackingUrl": "https://example.com/track/10042",
      "steps": [
        { "name": "Bestellt", "time": "Mo, 9:12 Uhr", "state": "done" },
        { "name": "Versendet", "time": "Di, 14:30 Uhr", "state": "current" },
        { "name": "Zugestellt", "state": "open" }
      ]
    }
  }
}
```

## Example 3: ask for a day (inputs)

```json
{
  "intentId": "faq_events",
  "name": "Tag wählen",
  "type": "a2ui",
  "instruction": "Nutze diese Vorlage, wenn jemand nach Veranstaltungen fragt und noch keinen Tag genannt hat.",
  "answer": { "text": "" },
  "a2ui": {
    "description": "Fragt nach dem Tag und der Art der Veranstaltung",
    "components": [
      { "id": "root", "component": "Card", "child": "content" },
      { "id": "content", "component": "Column", "children": ["day", "kind", "send"] },
      { "id": "day", "component": "DateTimeInput", "label": "Tag", "value": { "@path": "/form/day" }, "enableDate": true, "min": "today", "required": true },
      { "id": "kind", "component": "ChoicePicker", "label": "Was interessiert dich?", "value": { "@path": "/form/kind" }, "variant": "multipleSelection", "displayStyle": "chips", "options": [
        { "label": "Konzert", "value": "concert" },
        { "label": "Theater", "value": "theatre" },
        { "label": "Führung", "value": "tour" }
      ] },
      { "id": "send", "component": "Button", "child": "sendLabel", "variant": "primary", "action": { "event": { "name": "submit" } } },
      { "id": "sendLabel", "component": "Text", "text": "Anzeigen" }
    ],
    "data": {},
    "example": {}
  }
}
```

## Workflow

1. `ai_agent_list` (agents and their actions) and `ai_agent_resources` (their knowledge): which agent, and does it have the source for the values?
2. Agree with the user on what the card shows, in plain words.
3. `ai_template_create`. If it answers "Invalid layout: …", fix the components it names and send the whole template again.
4. `ai_playground_test` with a question a user would ask, and one that must **not** trigger the card. For a card with inputs, also ask a question that already contains the value: the agent should answer it instead of asking again. If it does not, check that it has a source for the answer, then sharpen `instruction`. The entry in `answers` then has an `a2ui` object, and `dataModel` in it holds the values. For a card with inputs the test ends with the card: filling it in works in the Hub playground.
5. Text but no card? The template was not chosen (sharpen `instruction`), or no value arrived (check the action or the knowledge, and the names in `source`).
6. You cannot see the card yourself. Ask the user to look at the preview in the Hub before the content deployment, and never claim that it looks good.
