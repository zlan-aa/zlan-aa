# zlan-aa

Freelance engineer focused on **verifiable delivery**: every project ships with runnable proof, not promises.

## What I do

- **WeChat Mini Programs & Mini Games** — native framework, canvas games, cross-device adaptation
- **Python backends** — Django 4.2 / 5 + DRF / PostgreSQL, dockerized from day one
- **Browser 3D (three.js / WebGL)** — interactive scenes, geometry & collision checks, auto-graded tasks
- **Automation & tooling** — CLI/MCP tool integration, agent workflows, E2E test pipelines

## Public sample projects

| Repo | What it demonstrates |
|---|---|
| [wxapp-cross-sample](https://github.com/zlan-aa/wxapp-cross-sample) | A complete WeChat Mini Program evaluation kit: task spec with acceptance criteria, seeded workspace containing 2 real defects, reference solution, and a 3-layer verifier (static check / pure-Node logic test / simulator E2E) with real execution logs |
| [django-pg-task-kit](https://github.com/zlan-aa/django-pg-task-kit) | A Django 4.2 + DRF + PostgreSQL evaluation kit: N+1 query and missing-transaction defects, per-criterion test suite, dockerized Postgres, reproducible grading |
| [web3d-task-sample](https://github.com/zlan-aa/web3d-task-sample) | A Web 3D (three.js) evaluation kit: a cabinet double-door hinge / angle-clamp / collision task with 8 weighted headless-Chromium checks, an anti-cheat gate, a Docker verifier, and a single-file [live showcase page](https://zlan-aa.github.io/web3d-task-sample/) |
| [django-pg-deploy-kit](https://github.com/zlan-aa/django-pg-deploy-kit) | A Django 5 + PostgreSQL 16 deployment-troubleshooting kit: 6 seeded deployment faults, a single-container one-command `deploy/start.sh` fix, and 18 weighted checks including restart re-verification and ENV_ERROR separation |

All repos follow the same principle: **task spec -> seeded workspace -> reference solution -> automated verifier -> real execution evidence**. MIT licensed, all original work.

## How I work

1. Read the spec, restate the acceptance criteria, agree on scope before writing code
2. Build the minimal runnable version first, then extend
3. Prove it works: automated checks plus logs, so you can re-run the verification yourself

Available for freelance work on [Fiverr](https://www.fiverr.com/lananaz) and [Freelancer.com](https://www.freelancer.com/u/zongqiangz).
