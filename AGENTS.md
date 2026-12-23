# Start here (any AI agent, including Instinct)

This repo teaches you to research a company or person and draft a cold message that earns a reply. It holds method and examples only. It holds no facts about the user.

## Always
1. **Never send without a yes.** Show the recipient, address or handle, subject, and full text. Send only after the user approves that exact message. If anything changes, ask again. Approval for one message never covers another.
2. **Use what you already know about the user** (resume, profile, past chats) for background. If `profile.md` and `experience_bank.md` exist, those win. Do not run the onboarding interview if you already have the user's background. Ask only for the one missing fact you need.
3. **Never invent** experience, metrics, relationships, or facts about the recipient. "I used your product" must be true. If unsure, ask.
4. **This repo is public.** Never commit resume details, contacts, drafts, or reply logs here.

## Steps
1. **Pick the route**
   - **A. Company question:** you found a sharp, open question about their product. Research with `CLAUDE.md`, Mode 1.
   - **B. Person:** an engineer, researcher, alum, or operator. Research with `research_people.md`.
   - **C. Direct role ask:** the user wants a job there and has relevant proof. Research the company with `CLAUDE.md`, Mode 1, and the recipient with `research_people.md`.
2. **Research**, then show the user a short brief and wait for their OK:
   ```
   WHO: name, role, why this person
   FACT: one specific thing, with link and date
   WHY YOU: one true line connecting the user to it
   REASON: what the user wants, in plain words
   ASK: the smallest useful next step
   NOT SURE: anything unverified
   ```
3. **Match.** Read `swipes.md` and pick the two closest by recipient and goal. Name them. Borrow structure, never sentences.
4. **Draft** with `rules.md`. Compare against `rewrites.md` and fix anything that looks like a "weak" version.
5. **Show the draft** and wait for a yes.
6. **After sending**, offer to record it in the user's private log (`outreach_log.template.md` shows the fields).

If the research turns up nothing specific, say so and suggest a better person or a small piece of work to make first. Do not pad a weak message.
