# My Claude Skills

Personal collection of Claude Code skills — backed up from all machines.

## Set up a machine (recommended)

Run the bootstrap on any new or existing machine — it installs all skills
globally (`~/.claude/skills`, available in every project), updates ones already
installed, adds a one-line reminder to `~/.claude/CLAUDE.md` so sessions check
for applicable skills before responding, adds a short "candid feedback" instruction (opinions and evaluations are judged on evidence, not just agreed with; routine coding stays direct), and sets up weekly auto-updates with
catch-up: a Monday 09:00 cron for machines that are on, plus a shell-startup
hook so a machine that was off catches up the next time a terminal opens (a
7-day timestamp guard keeps it to at most one real update per week).
Idempotent — re-run any time:

```bash
curl -fsSL https://raw.githubusercontent.com/spiosifidis/my-claude-skills/main/bootstrap.sh | bash
```

## Sessions opened on this repo need no install

`.claude/skills/` holds a relative symlink to every skill folder, so Claude Code
treats all of them as project skills whenever the working directory is this
repo — including claude.ai/code cloud sessions, which start from a fresh
container. After adding or removing a skill, regenerate the links:

```bash
for d in */; do d="${d%/}"; [ -f "$d/SKILL.md" ] && ln -sfn "../../$d" ".claude/skills/$d"; done
```

## Install one skill

```bash
npx skills add spiosifidis/my-claude-skills -s skill-name
```

## Install all skills (project scope)

```bash
npx skills add spiosifidis/my-claude-skills -s '*'
```

---

## Skills

### Token & Context Management
| Skill | When to use |
|---|---|
| caveman | Simple/repetitive tasks — cuts output ~75%. Say "caveman mode" |
| caveman-commit | Writing git commit messages |
| caveman-review | Code review / PR feedback |
| caveman-compress | Compress CLAUDE.md or memory files to save input tokens |
| caveman-help | Reference card for all caveman commands |
| savethetokens | Large codebases, long debug sessions, multi-file features |
| sequential-thinking | Complex schema changes, elusive bugs, large refactors |

### Browser Automation
| Skill | When to use |
|---|---|
| playwright-cli | Navigate sites, fill forms, screenshots, test UI, scrape data. Requires `npm install -g @playwright/cli@latest` first — this skill wraps that CLI, it doesn't bundle it |

### Design & UI
| Skill | When to use |
|---|---|
| frontend-design | Before building any UI — creates distinctive design plan |
| impeccable | After building UI — audit anti-patterns, polish |
| web-design-guidelines | Check code against Vercel web standards |
| shadcn-ui | Building components with Radix/Shadcn primitives |
| tailwind-v4-shadcn | Tailwind v4 + Shadcn setup, dark mode, CSS variables |
| motion | Framer Motion animations — scroll, drag, page transitions |

### React & Next.js
| Skill | When to use |
|---|---|
| nextjs | Any Next.js work — App Router, Server Actions, caching |
| vercel-react-best-practices | Writing or reviewing React/Next.js code for speed — 70 Vercel rules on waterfalls, bundle size, server rendering, re-renders. From vercel-labs/agent-skills (MIT) |
| react-hook-form-zod | Building forms with validation |
| zod | Schema validation — APIs, env vars, form data |
| access-control-rbac | Role-based access control, multi-role systems |

### Database & Backend
| Skill | When to use |
|---|---|
| supabase | Any Supabase work — auth, DB, RLS, Edge Functions, storage |
| supabase-postgres-best-practices | Writing/reviewing SQL, schema design, query optimization |

### Code Quality
| Skill | When to use |
|---|---|
| systematic-debugging | Any bug — always before proposing a fix |
| verification-before-completion | Always before saying "done" or committing |
| github-workflow | Task-to-PR workflow — branch, commit, create PR |
| find-docs | Look up current docs for any library (Next.js, Tailwind, Supabase…) instead of trusting training data. Uses the Context7 CLI via `npx ctx7@latest`, so it needs Node; works without login, `npx ctx7@latest login` raises the monthly quota. Queries go to Context7's servers — keep secrets and private code out of them. From upstash/context7 (MIT) |

### Writing & Content
| Skill | When to use |
|---|---|
| avoid-ai-writing | Remove AI-isms from written content |
| clean-user-facing-text | Final polish for prose you own: strip invisible Unicode, measure stylometry, rewrite once while keeping facts, voice and required disclosures. Needs `python3` on the machine (stdlib only). From guillaumemeyer/watermarks-remover (MIT) |
| invoice-organizer | Organize invoices/receipts for tax prep |

### Local Business: Visibility & Offer
| Skill | When to use |
|---|---|
| search | Check how Google's AI Overviews / AI Mode see a business: 12 parallel checks, ranked fixes, before-picture. Needs `python3` (stdlib only; scripts checked for Python 3.9, which is what stock macOS ships). Keys and spend counters are per computer, in `~/.config/claude-skills/`. Best with a free SerpApi key; keys live in `~/.config/claude-skills/keys.env`, never in chat. Third-party pack, origin unknown, no license stated: keep private |
| search-fixer | Draft the fixes `search` found and apply each only after a per-change yes; live-page and Business Profile edits need an owner approval code |
| search-tracker | Re-read the same questions weeks later and show before/after |
| offer | Research competitors' public offers, compare yours, and draft fixes plus an improved offer (Hormozi $100M Offers principles). `/offer <your site or product>`. Deep research by default (10-20 competitors); ask for a "quick first estimate" to keep it short. Saves to `offer-work/`. Translated to English from a third-party Greek pack, origin unknown: keep private |
| grow-business | Entry point for "what should I do to improve my website / grow my business?": suggests, one step at a time: baseline of today's numbers → `/search` → one page per keyword (Search Console + in-text links) → genuine reviews → ChatGPT Business Hub profile → `/offer` → measure against the baseline; step-by-step guides included, and starts nothing costly without a yes |

### Health / Athlisis
| Skill | When to use |
|---|---|
| goal-analyzer | Analyze health goals and progress data |

### Skill Management
| Skill | When to use |
|---|---|
| skill-creator | Build new custom skills |
| skill-scanner | Security-scan a skill before installing it — prompt injection, malicious scripts, excessive permissions. Its script runs with `uv` (stdlib + pyyaml, no network). From getsentry/skills |
| claude-doctor | Health-check a machine's Claude setup — skills, sync, permissions, missing CLIs. Runs weekly via bootstrap (Mon 09:30 + shell catch-up); run manually with `bash ~/.claude/skills/claude-doctor/scripts/doctor.sh` |

### Multi-Agent Delegation
| Skill | When to use |
|---|---|
| route | Delegate a substantial task to Codex (ChatGPT) as a background worker |

### Everything Else Installed

The remaining skills, listed so nothing is hidden. Each line is the start of the skill's own description; Claude picks them up by itself when a task matches.

| Skill | What it is for |
|---|---|
| athlisis-diet-plans | Use when creating or editing a client's diet plan in the Athlisis dietitian app — building meal options from a questionnaire, computing food quantities against calorie... |
| brainstorming | You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. |
| canvas-design | Create beautiful visual art in .png and .pdf documents using design philosophy. |
| changelog-generator | Create user-facing changelogs from git commits — analyzes commit history, categorizes changes, and rewrites technical commits into clear, customer-friendly release notes. |
| deploy-to-vercel | Deploy applications and websites to Vercel. |
| dispatching-parallel-agents | Run independent tasks concurrently by dispatching one subagent per task. |
| email-best-practices | Use when building email features, emails going to spam, high bounce rates, setting up SPF/DKIM/DMARC authentication, implementing email capture, ensuring compliance (C... |
| executing-plans | Execute a written implementation plan batch-by-batch with review checkpoints between batches. |
| file-organizer | Organize files and folders — understand context, find duplicates, suggest better structures, and automate cleanup. |
| finishing-a-development-branch | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured... |
| image-enhancer | Improve image quality — upscale resolution and enhance sharpness and clarity, especially for screenshots. |
| keeping-skills-current | Use when a session reveals that an existing skill is wrong, outdated, incomplete, or slower than what actually worked — or when the user corrects behavior that a skill... |
| mcp-builder | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. |
| next-dev-loop | Verify Next.js runtime behavior after editing app code. |
| react-email | Use when building HTML email templates with React components, adding a visual email editor to an application using the React Email visual editor, rendering emails to H... |
| receiving-code-review | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor a... |
| requesting-code-review | Dispatch an independent code-reviewer subagent to verify completed work meets requirements and catch issues the author is blind to. |
| resend | Use when working with the Resend email API — sending transactional emails (single or batch), receiving inbound emails via webhooks, managing email templates, tracking... |
| shannon | Autonomous AI pentester for web apps and APIs. |
| subagent-driven-development | Execute an implementation plan by dispatching a fresh subagent per task, with spec-compliance and code-quality review after each task. |
| test-driven-development | Red-green-refactor discipline — write the failing test before any implementation code. |
| theme-factory | Apply a visual theme (colors + fonts) to any artifact — slides, docs, reports, HTML landing pages. |
| using-git-worktrees | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native t... |
| using-superpowers | Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions |
| vercel-cli-with-tokens | Deploy and manage projects on Vercel using token-based authentication. |
| vercel-composition-patterns | React composition patterns that scale. |
| vercel-optimize | Use for Vercel cost and performance optimization on deployed projects, especially Next.js, SvelteKit, Nuxt, and limited Astro apps. |
| vercel-react-native-skills | React Native and Expo best practices for building performant mobile apps. |
| vercel-react-view-transitions | Guide for implementing smooth, native-feeling animations using React's View Transition API (`<ViewTransition>` component, `addTransitionType`, and CSS view transition... |
| web-quality-accessibility | Audit and improve web accessibility following WCAG 2.2 guidelines. |
| web-quality-audit | Comprehensive web quality audit covering performance, accessibility, SEO, and best practices. |
| web-quality-core-web-vitals | Optimize Core Web Vitals (LCP, INP, CLS) for better page experience and search ranking. |
| web-quality-performance | Optimize web performance for faster loading and better user experience. |
| web-quality-seo | Optimize for search engine visibility and ranking. |
| wordpress-router | Use when the user asks about WordPress codebases (plugins, themes, block themes, Gutenberg blocks, WP core checkouts) and you need to quickly classify the repo and rou... |
| wp-block-themes | Use when developing WordPress block themes: theme.json (global settings/styles), templates and template parts, patterns, style variations, and Site Editor troubleshoot... |
| wp-performance | Use when investigating or improving WordPress performance (backend-only agent): profiling and measurement (WP-CLI profile/doctor, Server-Timing, Query Monitor via REST... |
| wp-wpcli-and-ops | Use when working with WP-CLI (wp) for WordPress operations: safe search-replace, db export/import, plugin/theme/user/content management, cron, cache flushing, multisit... |
| writing-guidelines | Review docs/prose for Writing Guidelines compliance. |
| writing-plans | Turn a spec or requirements into a detailed step-by-step implementation plan before touching code. |
| writing-skills | Create new Claude Code skills or edit existing ones following proven structure and writing patterns, then verify they work before deployment. |
