# uz-dev-toolkit

Lightweight, zero-dependency Python utility library designed for regional developers building Telegram bots, payment integrations, and workflow automation pipelines.

## Why This Project Exists
Official SDKs and generic boilerplate templates often lack built-in helpers for localized input validation, regional currency formatting, and fault-tolerant webhook delivery. `uz-dev-toolkit` provides clean, tested, and ready-to-use primitives so developers do not have to rewrite repetitive infrastructure across every bot or micro-SaaS service.

## Key Features
- **Localized Phone Normalization (`normalize_uz_phone`)**: Parses raw user input with spaces, dashes, or missing country codes into strict `+998XXXXXXXXX` format and identifies mobile operators.
- **Currency & Amount Formatting (`format_uzs`)**: Converts numeric values into clean, readable UZS strings for receipts, invoices, and bot messages.
- **Resilient HTTP Client (`safe_request`)**: Zero-dependency JSON request wrapper with exponential backoff retries and timeout protection for unstable third-party webhooks.
- **Webhook Signature Verifier (`verify_hmac_signature`)**: Constant-time HMAC-SHA256 verification helper for securing incoming payment and bot callbacks.

## Installation

```bash
pip install git+[https://github.com/saidakbarai5-rgb/uz-dev-toolkit.git](https://github.com/saidakbarai5-rgb/uz-dev-toolkit.git)
