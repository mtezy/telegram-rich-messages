# Telegram Rich Messages API Reference
**Bot API 10.1 (June 11, 2026)** | Source: [core.telegram.org/bots/api](https://core.telegram.org/bots/api)

---

## Overview

Rich Messages are designed for **highly structured responses**: reports, AI-streamed answers, documentation, technical papers. Bots send them via `sendRichMessage` and can stream them with `sendRichMessageDraft`.

**Two formatting modes:**
- **Rich Markdown** — GitHub Flavored Markdown + HTML tags inline
- **Rich HTML** — Granular control with dedicated tags

---

## Limits

| Limit | Value |
|---|---|
| Max characters | 32,768 UTF-8 (incl. emoji alt text + formula source) |
| Max blocks | 500 (incl. nested, list items, table rows, quotes, details) |
| Max nesting depth | 16 levels |
| Max media attachments | 50 total (photos, videos, audio) |
| Max table columns | 20 |

---

## Methods

### `sendRichMessage`
```
POST https://api.telegram.org/bot<TOKEN>/sendRichMessage
```
Send a rich message. Bot must have rights to send included media. Returns `Message`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `chat_id` | Integer/String | Yes | Target chat |
| `message_thread_id` | Integer | No | Thread ID (topics) |
| `rich_message` | InputRichMessage | Yes | The rich message |
| `reply_markup` | InlineKeyboardMarkup/ReplyKeyboardMarkup/ReplyKeyboardRemove/ForceReply | No | Reply markup |
| `reply_parameters` | ReplyParameters | No | Reply parameters |

### `sendRichMessageDraft`
```
POST https://api.telegram.org/bot<TOKEN>/sendRichMessageDraft
```
Stream partial messages for **30-second preview**. Once finalized, call `sendRichMessage` to persist.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `chat_id` | Integer/String | Yes | Target chat |
| `message_thread_id` | Integer | No | Thread ID |
| `draft_id` | Integer | Yes | Unique draft identifier |
| `rich_message` | InputRichMessage | Yes | Partial content |

### `editMessageText` (rich_message param)
Edit existing rich message by passing `rich_message` instead of `text`.

---

## Data Structures

### `RichMessage`
The returned rich message object.
| Field | Type | Description |
|---|---|---|
| `blocks` | Array of RichBlock | Message content |
| `is_rtl` | Boolean | True if right-to-left |

### `InputRichMessage`
The message to send. Use **either** `html` or `markdown`.
| Field | Type | Description |
|---|---|---|
| `html` | String | HTML-formatted content |
| `markdown` | String | Markdown-formatted content |
| `is_rtl` | Boolean | Right-to-left |
| `skip_entity_detection` | Boolean | Skip auto-detection of URLs/emails/etc |

### `InputRichMessageContent`
Used in inline queries, guest queries, and Web App query results.
| Field | Type | Description |
|---|---|---|
| `rich_message` | InputRichMessage | The message |

---

## Block Types (RichBlock subtypes)

All blocks have `type` field indicating the block kind.

### Text Blocks

| Block | Type | Fields |
|---|---|---|
| **Paragraph** | `"paragraph"` | `text`: RichText |
| **Section Heading** | `"heading"` | `text`: RichText, `size`: 1-6 (1=largest) |
| **Preformatted** | `"pre"` | `text`: RichText, `language`: String (optional) |
| **Footer** | `"footer"` | `text`: RichText |
| **Divider** | `"divider"` | _(no additional fields)_ |

### Container Blocks

| Block | Type | Fields |
|---|---|---|
| **Blockquote** | `"blockquote"` | `blocks`: RichBlock[], `credit`: RichText (optional) |
| **Pullquote** | `"pullquote"` | `text`: RichText, `credit`: RichText (optional) |
| **Details (collapsible)** | `"details"` | `summary`: RichText, `blocks`: RichBlock[], `is_open`: Boolean |
| **List** | `"list"` | `items`: RichBlockListItem[] |
| **Collage** | `"collage"` | `blocks`: RichBlock[], `caption`: RichBlockCaption |
| **Slideshow** | `"slideshow"` | `blocks`: RichBlock[], `caption`: RichBlockCaption |
| **Thinking** | `"thinking"` | `text`: RichText (use custom emoji from https://t.me/addemoji/AIActions) |

### Table Blocks

| Block | Type | Fields |
|---|---|---|
| **Table** | `"table"` | `cells`: RichBlockTableCell[][], `is_bordered`: Boolean, `is_striped`: Boolean, `caption`: RichText |
| **Table Cell** | _(no type)_ | `text`: RichText, `is_header`: Boolean, `colspan`: Integer, `rowspan`: Integer, `align`: "left"/"center"/"right", `valign`: "top"/"middle"/"bottom" |
| **List Item** | _(no type)_ | `label`: String, `blocks`: RichBlock[], `has_checkbox`: Boolean, `is_checked`: Boolean, `value`: Integer, `type`: "a"/"A"/"i"/"I"/"1" |

### Media Blocks

| Block | Type | Fields |
|---|---|---|
| **Photo** | `"photo"` | `photo`: PhotoSize[], `has_spoiler`: Boolean, `caption`: RichBlockCaption |
| **Video** | `"video"` | `video`: Video, `has_spoiler`: Boolean, `caption`: RichBlockCaption |
| **Audio** | `"audio"` | `audio`: Audio, `caption`: RichBlockCaption |
| **Animation** | `"animation"` | `animation`: Animation, `has_spoiler`: Boolean, `caption`: RichBlockCaption |
| **Voice Note** | `"voice_note"` | `voice_note`: Voice, `caption`: RichBlockCaption |
| **Map** | `"map"` | `location`: Location, `zoom`: 13-20, `width`: Integer, `height`: Integer, `caption`: RichBlockCaption |

### Math & Anchor

| Block | Type | Fields |
|---|---|---|
| **Math Expression** | `"mathematical_expression"` | `expression`: String (LaTeX) |
| **Anchor** | `"anchor"` | `name`: String |

### Caption (RichBlockCaption)
| Field | Type | Description |
|---|---|---|
| `text` | RichText | Caption text |
| `credit` | RichText | Citation (HTML `<cite>`) |

---

## Inline Text Types (RichText subtypes)

All have `type` field. Use `text` field for content.

### Basic Formatting

| Type | Type String | Extra Fields |
|---|---|---|
| **Bold** | `"bold"` | _(none)_ |
| **Italic** | `"italic"` | _(none)_ |
| **Underline** | `"underline"` | _(none)_ |
| **Strikethrough** | `"strikethrough"` | _(none)_ |
| **Spoiler** | `"spoiler"` | _(none)_ |
| **Code** | `"code"` | _(none)_ |
| **Marked/Highlight** | `"marked"` | _(none)_ |
| **Subscript** | `"subscript"` | _(none)_ |
| **Superscript** | `"superscript"` | _(none)_ |

### Links & Entities

| Type | Type String | Extra Fields |
|---|---|---|
| **URL** | `"url"` | `url`: String |
| **Email** | `"email_address"` | `email_address`: String |
| **Phone** | `"phone_number"` | `phone_number`: String |
| **Bank Card** | `"bank_card_number"` | `bank_card_number`: String |
| **Mention** | `"mention"` | `username`: String |
| **Text Mention** | `"text_mention"` | `user`: User object |
| **Hashtag** | `"hashtag"` | `hashtag`: String |
| **Cashtag** | `"cashtag"` | `cashtag`: String |
| **Bot Command** | `"bot_command"` | `bot_command`: String |

### Special

| Type | Type String | Extra Fields |
|---|---|---|
| **DateTime** | `"date_time"` | `unix_time`: Integer, `date_time_format`: String |
| **Custom Emoji** | `"custom_emoji"` | `custom_emoji_id`: String, `alternative_text`: String |
| **Math (inline)** | `"mathematical_expression"` | `expression`: String (LaTeX) |
| **Anchor** | `"anchor"` | `name`: String |
| **Anchor Link** | `"anchor_link"` | `anchor_name`: String, `text`: RichText |
| **Reference** | `"reference"` | `name`: String, `text`: RichText |
| **Reference Link** | `"reference_link"` | `reference_name`: String, `text`: RichText |

---

## Rich Markdown Syntax

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

Paragraph text here.

**bold** / __bold__
*italic* / _italic_
~~strikethrough~~
`inline code`
==marked/highlighted==
||spoiler||

[inline URL](https://t.me/)
[inline email](mailto:user@example.com)
[inline phone](tel:+1234567890)
[inline mention](tg://user?id=123456789)

![custom emoji](tg://emoji?id=5368324170671202286)
![time format](tg://time?unix=1647531900&format=wDT)
$LaTeX inline math$

```python
preformatted code block
```

---

Divider above.

- unordered item
* unordered item
+ unordered item

1. ordered item
2. ordered item

- [ ] task unchecked
- [x] task checked

> blockquote

||Pullquote||

+++ Details summary
Hidden content here
+++

| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |

[^1]: Footnote reference
[^1]: Footnote definition
```

### DateTime format strings
| Format | Example | Description |
|---|---|---|
| `d` | 21 | Day (1-31) |
| `dd` | 21 | Day (01-31) |
| `ddd` | Sun | Abbreviated weekday |
| `dddd` | Sunday | Full weekday |
| `h` | 9 | Hour (1-12) |
| `hh` | 09 | Hour (01-12) |
| `H` | 21 | Hour (0-23) |
| `HH` | 21 | Hour (00-23) |
| `m` | 6 | Minute (0-59) |
| `mm` | 06 | Minute (00-59) |
| `M` | 6 | Month (1-12) |
| `MM` | 06 | Month (01-12) |
| `MMM` | Jun | Abbreviated month |
| `MMMM` | June | Full month |
| `y` | 2026 | Year |
| `yy` | 26 | Year (2-digit) |

---

## Example: Minimal Rich Message (JSON/API)

```json
{
  "chat_id": 123456789,
  "rich_message": {
    "markdown": "# Hello World\n\n**Bold text** and *italic* in a paragraph.\n\n- Item 1\n- Item 2"
  }
}
```

## Example: Rich Message with Table (HTML)

```json
{
  "chat_id": 123456789,
  "rich_message": {
    "html": "<h1>Report</h1><table><tr><th>Token</th><th>Price</th></tr><tr><td>SOL</td><td>$140</td></tr></table>"
  }
}
```

## Example: Streaming AI Response

```python
# Start streaming
draft_id = 1
for chunk in ai_stream:
    response = requests.post(
        f"https://api.telegram.org/bot{TOKEN}/sendRichMessageDraft",
        json={
            "chat_id": chat_id,
            "draft_id": draft_id,
            "rich_message": {"markdown": chunk}
        }
    )
    draft_id += 1

# Finalize
requests.post(
    f"https://api.telegram.org/bot{TOKEN}/sendRichMessage",
    json={
        "chat_id": chat_id,
        "rich_message": {"markdown": full_text}
    }
)
```
