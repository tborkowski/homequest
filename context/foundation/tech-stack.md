---
starter_id: 10x-astro-starter
package_manager: npm
project_name: homequest
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: true
---

## Why this stack

A solo developer building a small family task web app (up to 10 users, headroom for 100) in three after-hours weeks needs a stack that ships quickly and that coding agents handle well. The 10x Astro Starter is the recommended default for a JavaScript web app and clears all four agent-friendly gates: TypeScript throughout, convention-based layout, wide training-data coverage and current documentation. Per-person access links need a database for tokens and roles, which Supabase provides; the starter's login flow is not required and access keys replace it. The weekly list renewal is a light scheduled job that fits the edge runtime, so no external worker is needed for the MVP. Cloudflare Pages is the starter default, and CI runs on GitHub Actions with auto-deploy on merge. Scaffolding confidence is first-class, so occasional manual steps are possible.
