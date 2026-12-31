# Contributing to Prizlo

Thank you for helping build Prizlo!

## Scanner Maintenance Policy

To keep solo maintenance sustainable and fast:

- **Tier-1 Core Scanners (maintained by core):** Strictly capped at 3 frameworks:
  1. `Express` (with `Zod` / `Joi`)
  2. `Next.js App Router` (`app/api/**/route.ts` with `Zod`)
  3. `FastAPI` (with `Pydantic BaseModel`)
- **Community & Funded Scanners:** Additional frameworks (NestJS, Hono, Fastify, Go Gin, Django, Laravel, Spring Boot) are welcomed as pull requests implementing the `PrizloScanner` interface, or prioritized through [GitHub Sponsors](https://github.com/sponsors/dineshsingh1).

## Rules for `@prizlo/core` and `@prizlo/contract`

- **Zero Node.js built-ins** (`node:fs`, `node:path`, `node:child_process`) inside `packages/core/src` or `packages/contract/src`. Both packages must run identically in Node 22+, browsers, and Cloudflare Workers.
- Every scanner PR must include a minimal fixture repo and unit tests.
- Never commit secrets, tokens, or production API URLs.

## Pull Request Workflow

1. Fork the target repo and create a branch using Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
2. Run `pnpm -r typecheck && pnpm -r test && pnpm -r build && pnpm run lint:browser-bundle`.
3. By opening a PR, you confirm you have the right to license your contribution under the MIT License.
