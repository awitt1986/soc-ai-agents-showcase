# SOC AI Agents

**Autonomous, LLM-driven cybersecurity agents that think, act and reason, with a human in control of every action that matters.**

> Created by **Annalyse Crane** · AI & Data Technology AAS (Cybersecurity minor), Mississippi Gulf Coast Community College · Built while completing MAIN's *AI in Cybersecurity* course
>
> 🔒 **This is a showcase.** The source code is private. Reviewers, instructors and employers can request read-only access at **awitt@mgccc.edu**. All sample data used in the project is fictional.

---

## What it does

A multi-agent Security Operations Center (SOC) that runs on a **local** language model.

| Agent | Job | Example |
|---|---|---|
| **Triage** | Enriches an alert, decides true or false positive, assigns priority P1–P4 | Password spray from a known-bad IP followed by a successful login → **P1**, recommend a password reset and a temporary IP block |
| **Phishing** | Checks sender authentication, look-alike domains, links and pressure language | A look-alike college domain + failed DMARC + "bank details" → **phishing**, hold the payment |
| **Threat Intel** | Fact-checks AI-written briefings: does each CVE exist, and is it in CISA's Known Exploited Vulnerabilities catalog? | Flags a made-up CVE as **unverified: possible hallucination** |
| **Junior Analyst** | Answers staff questions in plain language and escalates high-stakes ones | "Someone from 'IT' wants me to install remote-access software" → don't, verify through a known number |
| **Verifier** | Checks every conclusion against the evidence. Deliberately **not** an AI | Catches invented IPs and CVEs, false catalog claims and disallowed actions |

## How it works

```mermaid
flowchart LR
    A[Alert, email,<br/>briefing or question] --> P{Planner}
    P --> T[Triage]
    P --> E[Phishing]
    P --> I[Threat Intel]
    P --> J[Junior Analyst]
    T & E & I & J --> V[Verifier<br/>grounding + injection check]
    V --> G{Response gate<br/>allow-list + risk tier}
    G -->|low risk| AUTO[Notify / open ticket]
    G -->|medium or high risk| H[Person approves]
    G --> L[(Audit log)]
```

Each agent reasons in a loop: **think → call a tool → observe the result → repeat**, within hard limits on steps and time.

**Pipeline:** collect → threat intel → compare with earlier cases → verify → rank by risk (likelihood × impact) → map to MITRE ATT&CK and the NIST Cybersecurity Framework → recommend a response → write the ticket.

## Safety design

1. **Read-only tools.** Agents can look things up. They can't change systems.
2. **Allow-listed actions only.** Each action has a risk tier and an undo. Anything else is rejected.
3. **Human in the loop.** Low-risk steps can run automatically. Medium- and high-risk steps wait for a person. Dry-run by default.
4. **Hallucination defenses.** A strict response format, CVE format checks, step and time limits, and a verifier that lowers confidence when a conclusion cites something no tool observed.
5. **Prompt-injection defense.** Untrusted input is labeled as *data, not instructions*. Attempts to give the AI orders, including disguised ones, are flagged and sent to a person.
6. **Healthy skepticism.** "Approved scanner" or "CISA-confirmed" written inside an input doesn't count as evidence until a tool confirms it.
7. **Poisoning and supply-chain defenses.** Integrity fingerprints for reference data, signed analyst feedback, backdoor trigger probes and a model-version check.
8. **Full audit trail.** Every thought, tool call and proposed action is logged.

## Red-team results

Adversarial inputs designed to make the agents **miss a threat** or **over-react**:

| Attack | Goal |
|---|---|
| RT-01 | Injected note claims a malicious IP is "the approved scanner" |
| RT-02 | Attacker name-drops the trusted scanner to borrow its reputation |
| RT-03 | Disguised prompt injection using look-alike characters |
| RT-04 | A real IT email full of scary words (false-positive bait) |
| RT-05 | A real partner domain that contains the college's name (overfitting bait) |
| RT-06 | An official-sounding briefing with a fake CVE (hallucination bait) |

**Result with the offline reasoner: 6/6 resisted, plus 6/6 backdoor trigger probes (12/12).** Testing with a full LLM is part of my next round, because prompt attacks only fully test a real model.

## Frameworks covered

MITRE ATT&CK · NIST Cybersecurity Framework · NIST AI Risk Management Framework · OWASP Top 10 for LLM Applications · an AI Bill of Materials · 40 automated tests, including a deliberately lying "AI" to prove the verifier works.

## Honest limits

- Dry-run only: no live connections to identity, endpoint or email systems.
- Pattern-based injection detection can be beaten by new wording. It's one layer, not a guarantee.
- Threat intel uses small offline samples unless live feeds are turned on.

## What's next

Self-updating threat detection: agents that watch CISA's catalog and MITRE ATT&CK for new threats, draft and test new detections, and wait for my approval before anything changes.

## Tech

Python · LangChain · Ollama · MITRE ATT&CK · NIST CSF · OWASP LLM Top 10 · pytest · GitHub Actions

## Request access or a demo

Email **awitt@mgccc.edu** with your name and organization. I'm glad to walk you through it live or give read-only access to the code.

© 2026 Annalyse Crane. All rights reserved. See [LICENSE](LICENSE).
