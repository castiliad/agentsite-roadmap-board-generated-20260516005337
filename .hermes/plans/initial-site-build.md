# Initial site build plan: Roadmap Board AgentSite

## Request
Create a static GitHub Pages site that demonstrates a local-first roadmap board for agent-maintained next steps. It should support search, priority filters, status columns, and browser-local status changes without a backend.

## Audience
- AgentSite maintainers
- Autonomous website improvement agents
- Technical reviewers evaluating static app behavior

## Site sections
- Browser-local behavior without a backend (local-first-behavior)
- Future agents update durable state by editing JSON (agent-maintenance)
- Static safety stays explicit (safety-boundaries)

## Proof/artifacts
- Roadmap data contract: src/data/roadmap.json is validated by npm run check:roadmap before build and deploy.
- Local-only behavior: Roadmap status changes use browser localStorage and are explicitly non-authoritative.
- Visual QA: npm run test:visual exercises search, priority filtering, and local status movement when the board is present.

## Assumptions
- The site remains static and deploys to GitHub Pages.
- No analytics, payments, fake customers, fake metrics, or unsupported claims are included.

## Scope
- Generate a safe first-pass landing page and repo guardrails.

## Non-goals
- Payment, analytics, custom domains, server runtime, and unsupported claims.

## Files expected to change
- `AGENTS.md`
- `.agent/**`
- `.github/workflows/deploy.yml`
- `package.json`
- `scripts/**`
- `src/**`

## Acceptance criteria
- Hero and core sections reflect the brief.
- Contracts exist and payment remains disabled/no-payment.
- `npm run qa` passes locally.
- GitHub Pages deploy succeeds and live URL contains `Roadmap Board AgentSite`.

## QA commands
```bash
npm run qa
npm audit --audit-level=moderate
```

## Deploy/verify
```bash
LIVE_URL="https://castiliad.github.io/agentsite-roadmap-board-generated-20260516005337/" EXPECT_TEXT="Roadmap Board AgentSite" REPO="castiliad/agentsite-roadmap-board-generated-20260516005337" npm run verify:deploy
```
