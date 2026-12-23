# Outreach Rules, Super Prompts & Swipe File

Use this file in **Mode 2 (Drafting)** after a Mode 1 Handoff Brief passes manual link verification. Every rule, prompt, and swipe here is domain-agnostic and pulls personal details exclusively from `profile.md` and `experience_bank.md`.

## Core Structure (Direct-Response Awareness)

Busy founders, CTOs, and hiring leads see dozens of templated outreach messages every week. Flattery, resume dumps, and vague requests to "pick your brain" get archived in seconds.

Every message follows a 4-beat structure built for skeptical, mobile-first readers:

1. **Human opener:** Disarms spam filters by sounding like a normal in-person intro.
2. **Verifiable hook:** Names one concrete artifact, doc detail, or competitor tradeoff you actually checked.
3. **Earned substance + open question:** Adds at most one tight line of relevant experience (if it directly earns the question) and asks about an unsolved tradeoff.
4. **Low-friction CTA:** Easy to say yes to on a phone screen without opening a calendar link or PDF.

---

## The 8 Core Rules

1. **Conversational opener:** Open face to face using the exact intro saved in `profile.md` (for example: `"Hey [First Name], my name is [Your Name], I'm a [role/status] working on [domain]."`). Never include forbidden disclosures (such as an exact graduation date or GPA) or filler like "I hope this finds you well."
2. **Verifiable hook, zero flattery:** Lead with one specific observation from a primary source (repo issue, doc page, changelog, public product flow, or named competitor). Zero praise ("huge fan," "love what you're building," "impressive," "exciting").
3. **Unsolved question, no answered FAQs:** Target an open issue, undocumented default, or active strategic tradeoff. Never ask something already answered on their landing page, pricing FAQ, or docs.
4. **Observation vs. diagnosis:** State only what is publicly observable. Never diagnose their business as "broken," "losing conversions," or "cannibalizing revenue" without internal data. Turn any tension into an open question.
5. **Low-friction CTA, zero attachments:** Close with an easy ask (for example, `"Would love to hop on a short call this week."` or an async Door-Opener swap). Never attach a PDF resume or drop cold links on Touch 1 unless explicitly requested.
6. **Experience cap:** Never regurgitate a resume. Include at most ONE blunt, factual sentence from `experience_bank.md`, and only if it directly earns the question. If nothing fits tightly, omit experience completely.
7. **Voice and mobile caps:** Zero em dashes. Short sentences and natural contractions. Read-aloud test: cut every phrase you would not say in a coffee shop.
   - Short DM target: **60 to 80 words** (hard max 80).
   - Cold email body target: **85 to 115 words** (hard max 120).
   - Default banned words (extend via `profile.md`): `delve`, `leverage`, `landscape`, `streamline`, `navigate`, `resonate`, `cutting-edge`, `curious`, `innovative`, `synergy`, `trajectory`, `reaching out`, `I came across`, `passionate`, `great fit`, `pick your brain`, `would love to connect`, `I've been following`, `super excited`.
8. **Strict verification gate:** Every product, pricing, issue, doc, or competitor claim must match the verified Handoff Brief or explicit user input. Flag any assumption or gap before printing the draft.

---

## Super Prompt 1: Short Message (DM)

Use for LinkedIn DMs, X DMs, or brief direct notes to hands-on owners (CTO, engineering lead, repo maintainer, product or design lead).

```text
You are a direct-response copywriter helping a sharp practitioner write ONE cold DM to a hands-on startup owner.

Goal: Earn a reply on a phone screen by entering ONE real, active technical, product, or operational problem already on the recipient's mind.

STRICT RULES (violating any rule is a failure):
1. Opener: Use the exact conversational intro from `profile.md`. Never include forbidden disclosures or "I hope you're well" / "I came across."
2. Hook: Lead with ONE specific, verifiable observation from the verified Handoff Brief (repo issue, doc quote, changelog, or tested product edge case). Zero flattery.
3. Observation vs. Diagnosis: State ONLY what was publicly observed. Never claim their product is "broken" or "hurting metrics" without internal data.
4. Core Question: Ask ONE sharp question about a tradeoff or gap that is publicly open or unanswered in their docs.
5. Structure: Hook (verified observation) -> Substance (1 crisp line showing why the tradeoff matters, strictly factual) -> Question -> Low-friction CTA.
6. Experience Cap: Include at most ONE blunt sentence from `experience_bank.md`, and ONLY if it directly earns the question. Otherwise omit completely.
7. CTA + Zero Attachments: Use the default CTA from `profile.md` (no PDFs, no cold links on Touch 1). Also provide one "Door-Opener CTA" swap ("Happy to send over my notes if useful.").
8. Length & Voice: 60 to 80 words total (hard max 80). Zero em dashes. Short sentences. Plain spoken voice matching `profile.md`. Avoid all banned words.
9. Verification Gate: Use ONLY verified facts from the Handoff Brief and user notes. Do NOT invent flags, metrics, issues, or architecture. If the input lacks a sharp open tension, STOP and list what is missing.

OUTPUT FORMAT:
1. Fact & Gap Gate: List every claim used and verify it matches the input. Flag any inference or missing detail.
2. Final DM (Default CTA) + exact word count.
3. Door-Opener CTA Variant (1-line swap).
4. Read-Aloud & 8-Rule Audit: Cut any stiff phrasing, confirm zero em dashes, and mark Pass/Fail on every rule.
```

---

## Super Prompt 2: Cold Email (Founder / Executive)

Use for founders, CEOs, or heads of function when pairing a verified product/doc fact with a named competitor or higher-level tradeoff.

```text
You are a direct-response copywriter writing a cold email to a startup founder or executive who triages email on mobile and ignores generic outreach in under 2 seconds.

STRICT RULES (violating any rule is a failure):
1. Subject Lines: Give 3 lowercase options, 4 to 7 words and 36 to 50 characters each, naming the exact product or competitor tension. Never mention "student," "applicant," "quick intro," or "hiring."
2. Opener: Use the exact conversational intro from `profile.md`. Never include forbidden disclosures.
3. Hook (Artifact + Competitor): Connect ONE verifiable public product/doc/changelog fact to ONE named competitor overlap or clear public tradeoff. Zero flattery.
4. No Armchair Strategy Guesses: Separate verified facts from hypotheses. Do NOT invent claims about revenue loss, credit cannibalization, churn, or internal roadmap. Jump straight from the two verified facts to an open question.
5. Substance & Core Question: Deliver 1 to 2 tight sentences grounded purely in observed facts (plus at most ONE blunt line from `experience_bank.md` if it directly earns the question). End the body with ONE high-signal question about an unsolved strategic or technical tradeoff.
6. CTA + Zero Attachments: Use the low-friction CTA from `profile.md`. Never attach a resume or ask "are you hiring?" Include one ultra-low-friction Door-Opener CTA alternative ("Worth comparing notes over email?").
7. Length & Voice: 85 to 115 words for the body (hard max 120). Zero em dashes. Short sentences, natural contractions. Match `profile.md` voice and avoid all banned words.
8. Verification Gate: Every product, pricing, release, or competitor claim must match the verified Handoff Brief. If the brief lacks a real tradeoff, STOP and state what manual check is needed.

OUTPUT FORMAT:
1. Verification & Inference Check: Separate (a) 100% verified facts from (b) any hypothesis or inference (cut guesses before printing the email).
2. 3 Mobile Subject Lines (with word count + character count).
3. Final Cold Email (plain text) + exact body word count.
4. Door-Opener CTA Variant.
5. Read-Aloud & 8-Rule Audit: Flag stiff phrasing, confirm zero em dashes, and mark Pass/Fail on every rule.
```

---

## Companion Prompt: Day 5 Follow-Up (1-Touch Bump)

Inboxes bury good first touches. Wait 4 to 6 days, then send one short reply in the same thread adding one tiny fresh detail.

```text
Write ONE 2-sentence follow-up (under 35 words) replying in the same thread to Touch 1.
Rules: Zero guilt ("just checking in," "did you see my last email," "bumping this to the top of your inbox" beyond a brief mention), zero em dashes, zero flattery. Add ONE fresh verified detail (for example, confirming the issue is still unassigned or reporting one extra test input), and keep the CTA effortless.

Original Touch 1: [Paste]
Fresh verified detail on Day 5: [Paste]
```

---

## Anonymized Swipe File

Treat these as structural blueprints, never copy-paste scripts. Every bracket must be replaced with a fact verified directly against the target's live public pages.

### Swipe 1: Technical DM (with earned 1-liner)

> Hey [First Name], my name is [Your Name], I'm a [role/status] working on [domain].
>
> I read through your API docs and noticed your default pipeline chunks PDFs by fixed token windows. On a recent project with dense tables, fixed windows split headers mid-row and dropped recall.
>
> Are you handling layout-aware parsing in-house, or leaving pre-processing to callers?
>
> Would love to hop on a short call this week.

*Door-Opener swap:* `Happy to send over a quick repro test if that's helpful.`

*Why it works:* Opens like a human, cites one verifiable doc default, earns the question with one short experience line, and asks about an active technical fork.

### Swipe 2: Product / Non-Engineering DM (no experience line)

> Hey [First Name], my name is [Your Name], I'm a [role/status] working on [domain].
>
> I walked through your public signup flow and pricing page today. The self-serve tier lists usage caps, though the billing FAQ does not specify whether failed API retries count against monthly quotas.
>
> Are you counting failed calls as billable right now, or still working out how to meter retries?
>
> Would love to hop on a short call this week.

*Door-Opener swap:* `Happy to send the two screens where it was unclear if useful.`

*Why it works:* Zero forced resume line, pure observation without accusing the company of hurting signups, and targets a concrete detail any product owner cares about.

### Swipe 3: Founder / CEO Cold Email (artifact + named competitor)

**Subject options:**
- `local pdf parsing vs hosted tier plans` *(7 words, 38 chars)*
- `pricing overlap between self-host and cloud` *(6 words, 43 chars)*
- `hosted tier wedge after local cli launch` *(7 words, 40 chars)*

> Hey [First Name],
>
> My name is [Your Name], I'm a [role/status] focused on [domain].
>
> Your changelog shows native builds now support optional local processing before calling the hosted API. Meanwhile, [Competitor] offers an open-source, self-hosted alternative under a permissive license without a managed search layer.
>
> You focused recent releases on higher-level data integrations. For smaller teams that do not need those integrations yet, what pulls them onto the hosted tier instead of running locally?
>
> Would love to hop on a short call to hear how you think about it.
>
> [Your Name]

*Door-Opener swap:* `Worth trading a couple quick notes over email?`

*Why it works:* Connects two verified public facts directly to a sharp strategic question without inventing guesses about internal revenue or churn.

### Swipe 4: Day 5 Follow-Up

> Hey [First Name], bumping this once in case it got buried. Saw issue #[number] is still unassigned, happy to send a minimal repro if it helps.

*Why it works:* Under 30 words, zero guilt, adds fresh status confirmation, and gives an easy yes/no reply path.

---

## Pre-Send Read-Aloud Checklist

Before hitting send, run this 20-second check:

- [ ] Read the message out loud. Would you actually say every word across a coffee table?
- [ ] Zero em dashes and zero banned AI phrases.
- [ ] Every URL, issue status, parameter name, and competitor claim was manually verified today.
- [ ] No diagnosis presented as fact (keep observations separate from guesses).
- [ ] No PDF resume attached and no unrequested cold links on Touch 1.
- [ ] Fits on a single mobile screen without scrolling (DM under 80 words, email body under 120 words).
