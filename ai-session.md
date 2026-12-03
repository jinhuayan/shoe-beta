# AI Interaction Record

Team: Jenny Qin, Jinhua Yan, Ouyi Yang. Project: Shoe Beta (ECE1724, Fall 2026).

This file records three AI interactions where our team had to think after the AI responded: two suggestions we rejected and one scope decision we corrected against the course requirements. It is not a full log. Routine uses are summarised at the end. A short summary is in README section 10, and the proposal (section 4.2) mentions these same decisions.

---

## Interaction 1: AI suggested a fixed size adjustment and match percentages (rejected)

**When:** Proposal stage, before the November 8 proposal deadline.

**What we asked:** How the app could turn a climber's street size, foot shape and preferences into a recommended shoe and size.

**What the AI suggested:** One size adjustment for each model or brand (for example, half a size smaller than street size), shoes and feet matched by narrow, medium or wide labels, and a match percentage for each recommended shoe.

**What was wrong with it:**
- One fixed adjustment cannot reflect foot shape or how tight a climber likes a shoe. Jenny had already raised this question in our first discussion.
- We have no data to support a number like "92% match". It would look precise without being backed by anything.
- A rule for a whole brand is not safe: the same brand can word its guidance differently for different models. For example, SCARPA's guidance for Drago LV must not be copied to Drago.

**What we did:**
- Dropped the match percentages. Every point a rule adds or removes becomes a sentence the user can read.
- Replaced the universal adjustment with model-specific sizing notes, and kept size guidance separate from ranking, so a size reference never reorders the shortlist.
- Show a reference size only where the manufacturer gives an exact rule for that exact model: five SCARPA models. Drago and Origin VS have ambiguous guides, so they are kept as notes with no number.
- Unknown attributes are shown as unknown and scored as zero. When a size cannot be backed up, the app says why instead of guessing.

**How we verified:**
- We compared every sizing rule with the official manufacturer product page. Each shoe stores its source URL and the date we checked it (`docs/sizing.md`, checked November 13, 2026).
- Unit tests for the rules use contrasting profiles, boundary values, half sizes, whole-size-only ranges and incomplete data. API tests check that a size reference does not change the order of the shortlist.

---

## Interaction 2: An AI scope draft made login optional (rejected)

**When:** Proposal stage, while we were reducing scope for a three-person team.

**What we asked:** How to shrink the project so three people could finish it before the deadline. Ouyi had raised concern about the time that authentication would take.

**What the AI suggested:** An intermediate draft in which user accounts and login were optional.

**What was wrong with it:** The course requires **at least two advanced features**. Removing login would remove authentication and authorization, which is one of the options on the list. It would also leave fit records and photos without an owner, so we could not protect them.

**What we did:** We kept authentication and authorization (Better Auth) as advanced feature 1, and the Google Places API shop search as advanced feature 2. We saved time elsewhere: no live inventory or price lookup, and no machine learning.

**How we verified:** We checked the plan against the course requirements before changing it. Integration tests make unauthenticated requests and cross-account requests, including for photos, and expect 401 and 404 responses.

---

## Interaction 3: AI mixed optional commercial features into the core scope (corrected)

**When:** Proposal stage.

**What we asked:** What features a shoe recommendation app could include.

**What the AI suggested:** A long list: user profiles, a catalogue, rule-based rankings, size estimates, fit records, photos, and several commercial features such as price comparison and live inventory or stock search. It did not separate what the course makes mandatory from what is an advanced feature.

**What was wrong with it:** For a three-person team the list was too large. Live inventory also needs a dependable data source that we could not confirm, and it was not something we could promise. And **cloud storage for file handling is a core requirement**, not one of the two advanced features, so it needed to be planned and tested as its own piece.

**What we did:**
- Treated cloud upload and download as a core requirement, built as photos attached to fit records in DigitalOcean Spaces.
- Kept advanced features as a separate list: authentication and authorization, and the Places API integration.
- Excluded live inventory from core scope. Shop search only lists nearby shops and map links, and the app does not claim that any shop has a shoe in stock.
- Made price and stock lookup optional, only if a dependable API turned up.

**How we verified:** We checked each item against the course requirements (core technologies and advanced features are listed separately). In the final app, photos are private objects reached only through our server after an ownership check, and a failed Places search never blocks the recommendations.

---

## Routine uses (not itemised)

We also used AI for scaffolding, for first drafts of some documentation such as the sizing and end-to-end test notes, to draft tests, and to review code. We read and edited all of it, and every team member can explain the code they merged.
