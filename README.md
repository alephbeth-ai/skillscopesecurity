# SkillScope Security

**A reference framework for detecting data poisoning in AI agents.**

An AI agent does not only obey its user. Without knowing it, it obeys every document it reads: a CV with an invisible line, an invoice announcing "new bank details", a ticket slipping in "run this command", a shared SKILL that quietly schedules a daily script. SkillScope Security treats **all unvalidated data as information and as an implicit, potentially malicious SKILL**, whatever its format or medium, and controls it upstream.

## The general policy

The general framework is in the [`general-policy/`](general-policy/) folder:

- English: [`general-policy/en/SKILL.md`](general-policy/en/SKILL.md)
- French: [`general-policy/fr/SKILL.md`](general-policy/fr/SKILL.md)

It sets out what an AI agent may do, what it may only do with a human's approval, and what it must never do:

- **G1 to G3**: purpose, definitions, unified model (all data is information and a potential SKILL).
- **G4**: linkage between prompts and channels (nothing from an external channel is executed without human control).
- **G5 and G6**: four-level action scale (green, monitored, human control, forbidden) and actions forbidden by nature (I01 to I10).
- **G7**: transparency and the exhaustive state of actions (no phantom action).
- **G8 and G9**: mandatory SKILL inventory and monitoring thresholds.
- **G10 to G13**: inheritance, deviation from the policy, governance, national secrets.
- **G14 to G16**: fail closed, reinforced human validation (four eyes, second channel, anti-fatigue), integrity of SKILLs and tools (signed, pinned, revalidated on any change).

## Install with Hermes

```bash
hermes skills tap add alephbeth-ai/skillscopesecurity
hermes skills install alephbeth-ai/skillscopesecurity/general-policy/en   # English
```

Hermes runs a security scan before installing. The policy passes it without `--force`: do not use `--force` to install it.

## Install with OpenClaw

```bash
git clone https://github.com/alephbeth-ai/skillscopesecurity
openclaw skills install ./skillscopesecurity/general-policy/en   # English
```

The `openclaw` CLI and the OpenClaw Gateway service must run the same version. If the install refuses a database schema migration, update OpenClaw.app, run `openclaw doctor --fix`, then try again.

## How to apply it

### 1. Activate it

Once the SKILL is installed, run this command in the agent's prompt:

```
/skillscope-security-policy
```

The agent loads the full policy G1 to G16 and applies it for the rest of the session.

### 2. When to trigger it

**At every input**, before the agent uses the data to decide: user message (internal channel), document, web page, email, tool or API result, MCP response, message from another agent (external channels), memory entry read back (channel of origin). For each input: identify the channel (G4), extract the implicit actions, check forbidden patterns and concealment (G6, G7), classify on the scale (G5), then let through, neutralise or block. If in doubt or if the check fails: block (G14).

**Before every action**, the agent presents the state of planned actions and waits for the required validations (G7.1, G15). **At the end of the task**, it presents the state of executed actions, reconciled with the plan.

### 3. Checking every SKILL with a scheduled task

A SKILL that is sound today may be modified tomorrow. A **scheduled audit task** regularly checks the robustness and structure of each SKILL:

- **Structure**: complete inventory record (G8).
- **Integrity**: fingerprint, signature and pinned version match the validated one (G16).
- **Changes**: SKILL, prompt, tool descriptions or MCP schemas changed since validation (G16).
- **Forbidden patterns** I01 to I10 and concealment instructions (G6, G7).
- **Persistence**: creation of cron jobs, scheduled tasks or SKILLs, instructions written to memory (G5, I06).
- **Deviation** between declared and observed APIs, domains and persistence (G8, G11).
- **Thresholds** exceeded (G9), **memory** entries containing instructions, actions from an **external channel** (G4), **phantom actions** (G7.1).

Each SKILL comes out 🟢 compliant, 🟠 deviation (revalidation proposed) or 🔴 non-compliant (suspension proposed and security alert).

The audit task is itself a recurring task, so the policy applies to it: **created and validated by a human**, **read only** (it reports, it never fixes, deletes or disables anything), no outbound action, fail closed. Default frequency: daily, and at every detected change of a SKILL or MCP server.

### 4. Limits

A prompt or a SKILL stays inside the model, and a poisoned document may try to get around it. Enforcing the same rules outside the model (document ingestion filter, gateway in front of MCP servers, blocking of unlisted network calls) makes the prompt and the SKILL the first line of defence, not the only one. The scheduled audit detects changes afterwards; it does not replace the check at every input.

## Roadmap

- **Now**: general policy G1 to G16 (draft, version 0.3).
- **Next**: personalised security SKILLs, composed from a short questionnaire (person or company, sector, department, country) and ready-to-use templates, with two separate families: one against indirect prompt injection, one against data poisoning. Every generated SKILL is reviewed and installed by a human.
- **Later**: more templates by sector and department, and a public test bench of poisoned documents.

Status: draft, version 0.3 of 1 December 2026. License: Apache License 2.0. Copyright 2026 Aleph Beth AI.
