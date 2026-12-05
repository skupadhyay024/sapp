# School ERP — Codex starter kit
Version 0.1 | Specification baseline, not runnable software.

Indian multi-tenant SaaS, ₹6–7/student/month, first deployment one school, initial commercial target 25, future 100–1,000 schools subject to capacity validation. Web, Android and iOS.

## Start here
1. Extract this archive into a new repository. Read AGENTS.md and docs/PRD.md.
2. Review open decisions in docs/ARCHITECTURE.md and confirm pilot workflows with the school.
3. Install Git, supported Node LTS, pnpm, Docker and Codex CLI (`npm install -g @openai/codex`). Run `codex` and authenticate using your eligible ChatGPT account. See https://developers.openai.com/codex/ for current setup.
4. Run `git init`, review files, commit baseline. Never commit secrets.
5. Give Codex the first prompt in docs/CODEX_PROMPTS.md. Approve its plan before implementation.
6. Work through ROADMAP tickets in order; record results in docs/PROGRESS.md. Do not deploy until release gates pass.

## Documents
PRD: scope and acceptance; ARCHITECTURE: boundaries and decisions; DATABASE: logical schema and invariants; SECURITY: threat model and controls; API_SPEC: contract; UI_GUIDELINES: interaction design; ROADMAP: backlog and gates; CODEX_PROMPTS: execution workflow; DEPLOYMENT: operations and costs. AGENTS.md governs all code changes.

No application code, credentials, cloud resources or validated benchmarks are included. Proposed commands for the future application become usable only after foundation implementation.
