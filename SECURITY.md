# Security policy

Suku Kata Colorizer is a single static page. It has no server, no database,
no accounts and no API keys. Text you type never leaves your browser.

Protections in place:
- All typed text is escaped before it is shown (no HTML injection).
- The one third-party script (jsPDF from cdnjs) is pinned to an exact version
  and checked with Subresource Integrity.
- Strict Content-Security-Policy, no framing, `nosniff` (see `vercel.json`).
- GitHub secret scanning and push protection are on; `main` is protected.

## Reporting a problem

Please report security issues privately through GitHub:
**Security → Report a vulnerability** on this repository. Do not open a
public issue. We aim to reply within 7 days.
