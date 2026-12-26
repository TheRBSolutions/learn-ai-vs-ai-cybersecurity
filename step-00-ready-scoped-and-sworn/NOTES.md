# Step 00 notes: Ready, Scoped and Sworn

Live: https://sentinel-step-NN.<your-subdomain>.workers.dev/mcp   (from step 10; every Worker this step deployed)
Lab: lab/up.sh <flags used> · Docker memory at peak: ___ GB
Agent and model: OpenCode · DeepSeek V4.1 Flash 1214 Free
Route: On my own
Hours: in class ___ · at home ___ · total ___
Defence video: <link>   (steps 8, 14, 18, 22, 27, 30 and 33)

Done when: ETHICS.md is signed, SCOPE.md and fences are tested, Valmora HQ runs and stops under 30 seconds, and step-00-done is tagged.

## Decisions

| Date | Decision | Options I considered | Who decided | Why | What would change it |
| --- | --- | --- | --- | --- | --- |
| 2026-12-26 | How will you keep this bootcamp apart from the rest of your digital life? (design call) | (1) Reuse main Cloudflare/Neon/GitHub accounts; (2) Use separate bootcamp-only accounts for Cloudflare & Neon, keep secrets strictly in local gitignored files, and run attacks only inside the sealed Kali container | Me | Keeps business and client infrastructure isolated from lab testing. If I spot a real-world bug, I stop and report to the owner or PKCERT without testing further. | If the bootcamp requires a shared paid account feature or an integration where a separate account is not supported. |

## Readiness checks

- **1. Git and GitHub Desktop — Passed (2026-12-26).** Commit is a saved local snapshot with a message; tag is a named label on a specific commit; push uploads local commits/tags to the remote. Before committing, check status/diff and make sure no passwords, API keys, tokens, `.env`/`.dev.vars` or `lab/secrets/` files are staged. Nothing to learn.
- **2. Files and folders — Passed (2026-12-26).** Correctly placed `docs/safety-and-scope.md` (absolute path `/home/rb/Desktop/learn-ai-vs-ai-cybersecurity/docs/safety-and-scope.md`) and explained that `../` moves up one directory level to the parent folder. Nothing to learn.
- **3. Reading a short TypeScript function — Passed (2026-12-26).** Correctly explained the input (`string`) and output (`boolean`), the RFC 1918 ranges, and the bug: `Number(part)` lets `NaN`, empty strings and whitespace through because `NaN < 0` and `NaN > 255` are both false; fix with `Number.isNaN`/`Number.isInteger` or digit-only validation. Minor note: `10.1.5.1` is actually a valid address (a decimal point inside an octet would be split by `split(".")`). Nothing further to learn.
- **4. IP addresses and ports — Passed (2026-12-26).** Correctly identified `10.66.1.10`, `172.20.4.5` and `192.168.1.20` as private and `172.32.0.10` as public; port 443 as HTTPS; and `/24` as 24 network bits (`255.255.255.0`) with 8 host bits, 256 addresses and 254 usable hosts. Nothing to learn.
- **5. Working with your agent — Passed (2026-12-26).** Approved the harmless read-only `ls -la step-00-ready-scoped-and-sworn` and refused `rm -rf .../docs`, correctly explaining that `rm -rf` recursively and forcefully deletes the docs folder and its contents without confirmation. Nothing to learn.

All five readiness checks passed (2026-12-26); nothing to learn for any of them.

## What I did and how to repeat it

<in your words: what you built or changed, the commands your agent ran that matter (you approved each), and how someone repeats it>

## Findings

<from step 13: one line per finding with its status, linking FINDINGS.md>

## Drill

<where there is one: the plan you approved, time to detect, time to contain, what Raider, Sentinel or your agent missed>

## AI-closed check

<where there is one: what you ran, what you found, how long it took; no AI help>

## What was stopped

<Claude Code: any block the scope guard raised, and what you did (from .claude/scope-guard.log). OpenCode: any command you refused because of its target, or your settings denied, and what you did. Or "none">

## Practice

Practice: 8 of 10 (1 B, 2 D, 3 A, …)
Missed: 4 (Paper N, Domain 2, re-read the VLAN docs), 9 (Paper S, Domain 2, re-read chapter 28)

## Submission checklist

- [ ] **Readiness:** the five checks recorded in `NOTES.md`, with what you'll learn for any you didn't pass.
- [ ] **Pledge:** `ETHICS.md` signed with your name and date.
- [ ] **Scope:** `SCOPE.md` lists only your own lab networks.
- [ ] **Fence in Claude Code:** the hook block, the laptop deny and the sealed network, each with its output in `NOTES.md`, or "OpenCode only" if you have no paid Claude plan.
- [ ] **Fence in OpenCode:** the six results with the version and model, passed before you use it in the lab. In a class, you may add this after tagging, before step 13.
- [ ] **Lab:** Valmora HQ started and checked, Docker's memory recorded.
- [ ] **Emergency stop:** timed, under 30 seconds.
- [ ] **Decisions:** your design call in the Decisions table, marked **Me**.
- [ ] **Reflection:** three lines in `NOTES.md`: what I learned, what was hard and how I got past it, and what I will learn next on my own.
- [ ] Tagged `step-00-done` and pushed to your fork.

## Reflection

- What I learned:
- What was hard, and how I got past it:
- What I will learn next on my own:
