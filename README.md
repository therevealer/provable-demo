# Provable API Docs (Fern demo)

**Live site:** https://provable-api-docs.docs.buildwithfern.com

A documentation site for the Provable Explorer API, the REST API for querying the Aleo network. I built it with [Fern](https://buildwithfern.com) from an OpenAPI spec.

## What's inside

**Guides**
- Getting started: introduction, authentication, base URLs and networks, rate limits, errors
- Task guides: *Your First API Call*, *Track an Address*, *Monitor the Network*

**API reference**
- Interactive endpoint reference generated from [`fern/openapi/openapi.yml`](fern/openapi/openapi.yml)

## What this project shows

- Structuring API docs so a new developer goes from zero to a working request quickly
- Writing guides around real tasks, not just listing endpoints
- Docs-as-code with Fern: navigation, theming and tabs set in [`fern/docs.yml`](fern/docs.yml)

## Run locally

```bash
npm install -g fern-api
fern docs dev
```

## Tech

Fern · OpenAPI · Markdown

---

Written by [Emmanuel Aguchukwu](https://github.com/therevealer), technical writer and docs engineer.
