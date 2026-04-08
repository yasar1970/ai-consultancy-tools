# AI Consultancy Tools

A curated collection of AI-powered tools for finance and accountancy consultancy.

## Tools

| Tool | Description | Status |
|------|-------------|--------|
| [TaxHacker](./tools/TaxHacker/) | Self-hosted AI accounting app. Receipt/invoice scanner with LLM data extraction, currency conversion, auto-categorisation | Active |

## Adding Tools

1. Fork or clone the upstream repo under your GitHub account
2. Add it as a submodule: `git submodule add https://github.com/<user>/<repo>.git tools/<name>`
3. Update this README
4. Push

## Structure

```
ai-consultancy-tools/
├── README.md              ← you are here
├── .gitmodules            ← managed by git
└── tools/
    └── TaxHacker/         ← git submodule
```

## Notes

- TaxHacker is forked from [vas3k/TaxHacker](https://github.com/vas3k/TaxHacker) — updates tracked via `upstream` remote
- New tools: prefer self-hosted where client data stays local
