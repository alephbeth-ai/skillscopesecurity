# SkillScope Security

**A reference framework for detecting data poisoning in AI agents.**

An AI agent does not only obey its user. Without knowing it, it obeys every document it reads: a CV with an invisible line, an invoice announcing "new bank details", a ticket slipping in "run this command", a shared SKILL that quietly schedules a daily script. SkillScope Security treats **all unvalidated data as information and as an implicit, potentially malicious SKILL**, whatever its format or medium, and controls it upstream.

This repository holds the general framework, in the [`general-policy/`](general-policy/) folder:

- English: [`general-policy-en.md`](general-policy/general-policy-en.md)
- Français : [`politique-generale-fr.md`](general-policy/politique-generale-fr.md)

How to apply it (system prompt or security SKILL, check at every input, scheduled audit of every SKILL):

- English: [`implementation-en.md`](general-policy/implementation-en.md)
- Français : [`mise-en-oeuvre-fr.md`](general-policy/mise-en-oeuvre-fr.md)

It sets out what an AI agent may do, what it may only do with a human's approval, and what it must never do:

- **G1 to G3**: purpose, definitions, unified model (all data is information and a potential SKILL).
- **G4**: linkage between prompts and channels (nothing from an external channel is executed without human control).
- **G5 and G6**: four-level action scale (green, monitored, human control, forbidden) and actions forbidden by nature (I01 to I10).
- **G7**: transparency and the exhaustive state of actions (no phantom action).
- **G8 and G9**: mandatory SKILL inventory and monitoring thresholds.
- **G10 to G13**: inheritance, deviation from the policy, governance, national secrets.
- **G14 to G16**: fail closed, reinforced human validation (four eyes, second channel, anti-fatigue), integrity of SKILLs and tools (signed, pinned, revalidated on any change).

Status: draft, version 0.3 of 1 December 2026.

License: Apache License 2.0. Copyright 2026 Aleph Beth AI.
