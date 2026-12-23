# Outreach Rules & Prompts

Use this file in **Mode 2 (Drafting)** after a Mode 1 Handoff Brief passes manual link verification. Personal details come only from `profile.md` and `experience_bank.md`, or from the resume and profile your agent already has. Examples live in `swipes.md`; weak vs. strong lines live in `rewrites.md`.

**Routes:** A = company question, B = person, C = direct role ask (see `AGENTS.md`). The 8 rules apply to all three. The two prompts below are for route A. For B and C, use the rules plus the two closest swipes.

## Core Structure (Direct-Response Awareness)

Busy founders, CTOs, and hiring leads see dozens of templated outreach messages every week. Flattery, resume dumps, and vague requests to "pick your brain" get archived in seconds.

Every message follows a 4-beat structure built for skeptical, mobile-first readers:

1. **Human opener:** Disarms spam filters by sounding like a normal in-person intro.
2. **Verifiable hook:** Names one concrete artifact, doc detail, or competitor tradeoff you actually checked.
3. **Earned substance + open question:** Adds at most one tight line of relevant experience (if it directly earns the question) and asks about an unsolved tradeoff.
4. **Low-friction CTA:** Easy to say yes to on a phone screen without opening a calendar link or PDF.

For routes B and C, the reason for writing goes in the first two paragraphs. Do not make a reader guess that the user wants a job.

Do not let every message share one skeleton. Vary the opening and order to match the chosen swipes.

---

## The 8 Core Rules

1. **Conversational opener:** Open face to face using the exact intro saved in `profile.md` (for example: `"Hey [First Name], my name is [Your Name], I'm a [role/status] working on [domain]."`). Never include forbidden disclosures (such as an exact graduation date or GPA) or filler like "I hope this finds you well."
2. **Verifiable hook, no generic praise:** Lead with one specific observation from a primary source (repo issue, doc page, changelog, public product flow, or named competitor). Cut empty praise ("huge fan," "love what you're building," "impressive," "exciting"). A true, specific line about how their work helped the user is fine.
3. **A question worth answering:** Never ask something they already answered publicly. For route A, target an open issue, undocumented default, or active strategic tradeoff. For B, ask something only this person can answer. For C, ask about the role directly.
4. **Observation vs. diagnosis:** State only what is publicly observable. Never diagnose their business as "broken," "losing conversions," or "cannibalizing revenue" without internal data. Turn any tension into an open question.
5. **Fit the ask to the person, zero attachments:** Ask for interest before time. Use one ask only.
   - Stranger, busy: a one-line answer, or "want me to send it?"
   - Peer or alum: one specific question.
   - Small-company founder, route C: whether they would consider the role.
   - Already replied: a short call, with times.
   - Links: at most ONE, only if it is work made for them or directly proves the point. No resume, portfolio homepage, or calendar link on Touch 1 unless they ask for it. `profile.md` can be stricter.
   - Evidence: [Gong](https://www.gong.io/blog/cold-email-stats) reports that asking for interest performs best in cold sales email. Job outreach is different, so treat it as a starting point and check it against your own log.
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
7. CTA + Zero Attachments: Use ONE ask that fits the person (rule 5 above). No PDFs. At most one link, only if it directly proves the point. Also provide one "Door-Opener CTA" swap ("Happy to send over my notes if useful.").
8. Length & Voice: 60 to 80 words total (hard max 80). Zero em dashes. Short sentences. Plain spoken voice matching `profile.md`. Avoid all banned words.
9. Verification Gate: Use ONLY verified facts from the Handoff Brief and user notes. Do NOT invent flags, metrics, issues, or architecture. If the input lacks a sharp open tension, STOP and list what is missing.

OUTPUT FORMAT:
1. Fact & Gap Gate: List every claim used and verify it matches the input. Flag any inference or missing detail.
2. Final DM + exact word count.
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
6. CTA + Zero Attachments: Use ONE ask that fits the person (rule 5 above). Never attach a resume or ask "are you hiring?" Include one ultra-low-friction Door-Opener CTA alternative ("Worth comparing notes over email?").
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

## Pre-Send Read-Aloud Checklist

Before hitting send, run this 20-second check:

- [ ] Read the message out loud. Would you actually say every word across a coffee table?
- [ ] Zero em dashes and zero banned AI phrases.
- [ ] Every URL, issue status, parameter name, and competitor claim was manually verified today.
- [ ] No diagnosis presented as fact (keep observations separate from guesses).
- [ ] No PDF resume. At most one link, and it directly proves the point.
- [ ] For routes B and C, the reason for writing is clear by the second paragraph.
- [ ] Two swipes named, structure borrowed, no sentences copied.
- [ ] Every claim about the user is true.
- [ ] The user approved this exact message and recipient.
- [ ] Fits on a single mobile screen without scrolling (DM under 80 words, email body under 120 words).
