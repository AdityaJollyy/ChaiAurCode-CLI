# ChaiAurCode CLI

An interactive Node.js command-line tool that clones a website's landing page for offline viewing, or builds a small web app from a plain-English prompt, both driven by a Google Gemini agent.

**Demo video:** https://youtu.be/n1Ix4U0-IJs

## What it does

Run one command and pick from a menu:

1. **Clone a website**: give it a URL and it saves the page's HTML, CSS, JavaScript, images and fonts into a local folder, with every link rewritten so the page opens offline.
2. **Mini Cursor**: describe an app (for example "a todo list with a dark theme") and the AI creates a folder with separate `index.html`, CSS and JavaScript files.

Both modes use the same pattern: Gemini runs a step-by-step agent loop (`START → THINK → TOOL → OBSERVE → OUTPUT`) and calls local JavaScript tools that do the real work on your machine.

## Features

### Website cloner (`agent.js`)
- Downloads the landing page HTML (30 second timeout) and parses it with Cheerio.
- Finds and downloads assets from:
  - `img` `src`, `data-src`, `data-lazy-src` and `srcset`
  - Next.js optimised images (`/_next/image?url=...`), saved as the original file
  - `<link href>` (stylesheets, icons, preloads) and `<script src>`
  - `url(...)` references inside inline `<style>` blocks
  - `url(...)` references inside downloaded CSS files (fonts, background images)
- Downloads up to 10 assets at a time (`p-limit`), with a 15 second timeout per asset.
- Saves assets from other domains under `external/<domain>/...` so nothing clashes.
- Rewrites every reference in the HTML and CSS to the local copy, then runs a clean-up pass on `index.html`.
- Retries Gemini calls with exponential backoff when the API returns a rate-limit (429) error.

### Mini Cursor (`minicursor.js`)
- Takes a prompt describing the app you want.
- The AI plans the project, creates a folder and writes separate HTML, CSS and JS files into it.
- Files are created in the folder you ran the CLI from.

### CLI (`cli.js`)
- Gradient ASCII banner (figlet + gradient-string) and an animated welcome message.
- Arrow-key menu with Inquirer.
- Checks that the URL is valid before cloning.
- Spinner while cloning, then prints the output folder and how many assets were saved.

## Tech stack

- Node.js (ES modules)
- [OpenAI Node SDK](https://github.com/openai/openai-node) pointed at Gemini's OpenAI-compatible endpoint
- Cheerio for HTML parsing
- p-limit for concurrent downloads
- Inquirer, chalk, chalk-animation, figlet, gradient-string and nanospinner for the terminal UI
- dotenv for the API key

## How it works

```mermaid
flowchart LR
    CLI[cli.js menu] -->|Clone a website| A[agent.js]
    CLI -->|Use Mini Cursor| M[minicursor.js]
    A <-->|JSON steps| G[Gemini]
    M <-->|JSON steps| G
    A --> T1[cloneWebsiteLandingPage]
    A --> T2[fixHtmlAssets]
    M --> T3[createProjectFolder / createFile]
    T1 --> O1[cloned-hostname/]
    T3 --> O2[your-app/]
```

The model answers with one JSON step at a time. When it asks for a `TOOL`, the script runs that function and sends the result back as an `OBSERVE` step, until the model returns `OUTPUT`.

## Getting started

### Prerequisites

- Node.js 20 or newer (the code uses the built-in `fetch` and `AbortSignal.timeout`, and `p-limit` 7 needs Node 20)
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

### Setup

```bash
git clone https://github.com/AdityaJollyy/ChaiAurCode-CLI.git
cd ChaiAurCode-CLI
npm install
cp .env.example .env
```

Then put your key in `.env`:

| Variable | What it is |
| --- | --- |
| `GEMINI_API_KEY` | Google Gemini API key. Needed for both modes, since the cloner is also run by the AI agent. |

### Run

```bash
node cli.js
```

You can also run the cloner on its own:

```bash
node agent.js https://example.com
```

## Output

### Cloned website

```
cloned-example.com/
├── index.html          # Page with all asset paths rewritten to local files
├── _next/static/...    # Same-site assets keep their original URL path
├── assets/logo.svg     #   (whatever paths the site uses)
└── external/           # Assets from other domains, kept by domain
    └── fonts.gstatic.com/...
```

The tool also creates empty `images/`, `css/` and `js/` folders up front; they only fill up if the site itself stores files under those paths.

Open `index.html` in your browser.

### Mini Cursor project

The AI picks the folder and file names. A typical result:

```
todo-app/
├── index.html
├── style.css
└── script.js
```

## Project structure

```
ChaiAurCode-CLI/
├── cli.js          # Entry point: banner, menu, runs the cloner or Mini Cursor
├── agent.js        # Website cloner agent and its tools
├── minicursor.js   # Prompt-to-app agent and its file tools
├── .env.example
└── package.json
```

## Known limitations

- It clones the page as it arrives from the server. Content that a site builds later in the browser with JavaScript may not appear.
- Some sites block scripted requests, so a clone can come back with missing assets.
- The Gemini model names are set in the code (`gemini-1.5-flash` in `agent.js`, `gemini-2.0-flash` in `minicursor.js`). Google retires older models over time, so if requests start failing, change the `model` value to a current Gemini model.
- Mini Cursor has no retry on rate-limit errors yet.
- There are no automated tests.
