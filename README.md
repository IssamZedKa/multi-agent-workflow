# Multi-Agent Workflow

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/multi-agent-workflow/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Single AI prompts break down on multi-step business tasks that need checking and handovers.

## Solution

Demo of specialised agents passing work between each other — research, drafting, review — with a human approval step.

## Features

- Role-based agents (research, writer, reviewer)
- Step-by-step task handover
- Human approval before final output
- Full run log

## How it works

1. Task submitted
2. Agents process in sequence
3. Human approves final result

## Tech stack

HTML, CSS, JavaScript (static demo); production: n8n / agent framework + APIs

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
