# AI Virtual Assistant (Drop‑in Website Widget)

This repo contains a **vanilla JavaScript + CSS** chat widget you can embed on any website. It adds a floating chat icon in the bottom corner; clicking it opens a chat window and calls your chatbot server.

### What’s in this repo

- **`ai-assistant-widget.js`**: the embed script (creates UI + calls your server)
- **`ai-assistant-widget.css`**: widget styles
- **`demo.html`**: basic demo page
- **`deploy`**: one-off deploy notes (SSH/SCP commands)

## Quick install (drop into any HTML site)

1) Host these two files somewhere public (your website or a CDN):

- `ai-assistant-widget.css`
- `ai-assistant-widget.js`

2) Add the CSS in your `<head>` and the script before `</body>`:

```html
<!-- In <head> -->
<link rel="stylesheet" href="https://YOUR_DOMAIN/ai-assistant-widget.css" />

<!-- Before </body> -->
<script
  src="https://YOUR_DOMAIN/ai-assistant-widget.js"
  data-server-url="https://YOUR_CHAT_SERVER/"
  data-client-site="example.com"
></script>
```

That’s it — the widget **auto-initializes** and appears on the page.

## Configuration (`data-*` attributes)

All configuration is done via `data-*` attributes on the `<script>` tag:

- **`data-server-url`**: the server endpoint to call.
  - Default (from code): `http://chatbot.zakishirwani.com/`
  - Recommended: set this to your own **HTTPS** endpoint (see “Troubleshooting”).
- **`data-client-site`**: sent as the `client_site` query param.
  - If omitted, the widget uses `window.location.hostname`.
- **`data-position`**: `br` (bottom-right, default) or `bl` (bottom-left)
- **`data-title`**: header title (default: `AI Virtual Assistant`)
- **`data-subtitle`**: header subtitle (default: `Ask me anything about this website`)
- **`data-greeting`**: the first assistant message shown when the chat opens
- **`data-brand-color`**: e.g. `#2563eb`
- **`data-max-context-chars`**: max characters of prior conversation to include as context
  - Default (from code): `5000`

Example:

```html
<script
  src="/assets/ai-assistant-widget.js"
  data-server-url="https://chat.example.com/ask"
  data-client-site="example.com"
  data-position="br"
  data-title="AI Assistant"
  data-subtitle="Ask questions about our services"
  data-greeting="Hi! How can I help?"
  data-brand-color="#2563eb"
  data-max-context-chars="5000"
></script>
```

## Server API contract

The widget calls your server as:

- **Method**: `GET`
- **URL**: `data-server-url` (or default `http://chatbot.zakishirwani.com/`)
- **Query params**:
  - **`client_site`**: from `data-client-site` (or derived from the current hostname)
  - **`prompt`**: the user message plus up to `data-max-context-chars` of prior conversation context

### Response format

The widget works best if your server responds with JSON:

```json
{ "answer": "..." }
```

It can also handle plain text responses.

## Local demo

Because browsers restrict some features when opening HTML directly from disk, run a tiny local server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/demo.html`.

## Troubleshooting

### CORS

Because the widget runs on your website but calls your chat server, your server must allow cross-origin requests (CORS). At minimum, your responses should include:

- `Access-Control-Allow-Origin: https://YOUR_SITE` (or `*` for testing)

If you see `Failed to fetch`, it’s often a CORS misconfiguration.

### HTTPS / mixed content

If your website is loaded over **HTTPS** but `data-server-url` is **HTTP**, the browser will block the request as “mixed content”. Use an **HTTPS** `data-server-url`.

### Example: Nginx CORS headers

```nginx
location /ask {
  add_header Access-Control-Allow-Origin "*" always;
  add_header Access-Control-Allow-Methods "GET, OPTIONS" always;
  add_header Access-Control-Allow-Headers "Content-Type, Accept" always;
  add_header Vary "Origin" always;

  if ($request_method = OPTIONS) {
    return 204;
  }

  # ... proxy_pass / app config ...
}
```
