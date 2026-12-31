# Security Policy

## Supported Versions

| Version | Supported |
| --- | :---: |
| `main` / latest `1.x` | Yes |
| `< 1.0` | Best effort |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report privately using **GitHub Security Advisories** on the affected repository under `https://github.com/prizlo/<repo>/security/advisories/new`. We aim to acknowledge reports within 48 hours.

## OWASP Agentic 5-Lock Security Model

Prizlo's Cloudflare Worker enforces five default security locks:

1. **Read-Only MCP Default:** `MCP_ALLOW_MUTATIONS=false` allows only `GET`/`HEAD` calls unless an endpoint explicitly opts in via `allowMcpMutation: true`.
2. **Hard Production Kill-Switch:** Both build verification and runtime proxy reject forbidden production hostnames/paths matching the denylist.
3. **Immutable Tool Pinning:** Generated `PrizloManifest` carries a deterministic SHA-256 hash compiled directly into the Worker bundle; no dynamic third-party tool loading occurs.
4. **Token & Cookie Isolation:** Human browser sessions use HttpOnly HMAC-SHA256 cookies; MCP uses 24h scoped HMAC Bearer JWTs (`aud: "prizlo-mcp"`). Portal cookies and upstream secrets are stripped before reaching Stage APIs or LLM context.
5. **Untrusted Data Framing:** Stage API responses returned via MCP are wrapped in explicit untrusted-data framing to defend against indirect prompt injection.
