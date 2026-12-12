---
name: journal-fit
description: Suggest which journals fit a manuscript and how realistic each one is, as a tiered shortlist (stretch / realistic / safe) with the evidence and the likely editorial objections for each. Use whenever the user asks where to submit a paper, which journal fits, whether a journal is a good target, what to try after a rejection, or how a draft would fare at a specific journal, even if they only paste an abstract and say "where should this go?". Builds or updates the shared journal profiles used by manuscript-prep.
---

# journal-fit

Help Stephen decide where to send a paper. The output is a short, tiered list of journals with the reasons for each, not a probability. He's a mitochondrial bioenergetics and physiology researcher (skeletal muscle, kidney, respirometry, toxicology), so the usual candidate pool is applied physiology, renal, mitochondrial and toxicology journals plus the broader titles above them.

Follow `lgtm` (report what matters, keep it short) and `beep-boop-not` for any prose.

## What not to claim

Don't give a percentage chance of acceptance. Journal acceptance rates are self-reported, years old, mix desk rejections with full reviews, and say nothing about this paper. A number would look precise and be invented. What you can say honestly is how well the paper matches what the journal publishes and what an editor would object to. If Stephen asks for odds anyway, give the tier and the reasons, and quote any published acceptance rate with its source and year as background only.

## Step 1: Get the paper's essentials

From the abstract, draft or Stephen's description, pull out:
- the main finding in one sentence, and how novel it is (first report, extension, replication, methods)
- model and scope (species, strain, tissue, in vitro vs in vivo, human data, n)
- type of paper (original research, methods, short report, review)
- what's thin: single sex, small n, no mechanism, one time point, no human relevance
- any constraints he gives: open access required, APC budget, speed, a journal he's already been rejected from, a society he wants to publish with

If he hasn't said whether the paper is unpublished or confidential company work, that matters for Step 2.

## Step 2: Find where similar work is published

Searching sends text to outside services. Search with keywords and the published-literature framing of the question, not pasted paragraphs of unpublished results or company-confidential data.

Use whatever is available, in roughly this order:
1. The draft's own reference list. Count which journals the cited papers appear in, weighted toward the last 5 years. Where you cite is a strong signal of where your readers are.
2. PubMed `search_articles` / `find_related_articles` on the core topic and model, last 3–5 years.
3. Consensus `search` or Elicit `search_papers` for semantically close papers.
4. Scite `search_literature` if the others are thin.

Tally journals across the close papers. Ten close papers in one journal beats one paper in a famous journal.

## Step 3: Build the candidate list

Take the 6–10 journals that came up most, plus one or two Stephen named. For each candidate, check or create its profile in `C:\Users\decke\.claude\journal-profiles\` (format in `_TEMPLATE.md` there). For journal-fit you only need the Scope, Article type limits and Submission practicalities sections filled. Leave the rest for manuscript-prep. Fetch the live author-instructions page to fill it, record the URL and `checked:` date, and write "not stated" for anything you can't find.

Publisher sites often refuse automated fetches (403, 402, or a redirect to a login). When a fetch fails, open the page in the built-in browser instead, which gets through most of them, and read it with `get_page_text`. Publishers also reorganize their author pages, so a 404 usually means the URL moved rather than the page being gone: load the journal's author-information index and take the real link from there. If the browser is refused too, say which journals have unverified guidelines and what the row rests on instead (usually the published record), rather than filling the profile from memory.

Screen out:
- journals whose scope excludes the work (e.g., no animal-only studies, clinical only)
- article types that don't exist there for this kind of paper
- anything predatory or on a watch list. If unsure, check the journal's indexing (MEDLINE/PubMed, Web of Science) and the publisher. Say so if you couldn't check.
- journals that break his stated constraints (APC, OA, prior rejection)

## Step 4: Tier them

Place each remaining journal in one of three tiers by matching the paper against what the journal actually publishes:

- **Stretch**: the journal publishes this topic but usually with more than this paper has (mechanism, human data, multiple models, broader impact). Worth a try if he's willing to lose 4–8 weeks to a possible desk reject.
- **Realistic**: close papers appear there regularly at about this scope and depth.
- **Safe**: clear scope match, and the paper meets or exceeds the typical depth there.

For each journal give, briefly:
- why it's in that tier, pointing to 1–3 specific recent close papers (title, year, DOI)
- the objection an editor there would most likely raise ("single sex", "descriptive without mechanism", "better suited to a specialty journal")
- practical items: word limit for the article type, APC/OA, time to first decision if published, anything awkward (strict figure limit, required human relevance)

## Step 5: Optional red team

For the top stretch or realistic choice, offer to run `council` in `redteam` mode with the role set to "handling editor at [journal]" and the abstract plus key results as the material (after council's own data check). Don't run it unless he says yes, because it uses quota on three services.

## Output

Lead with the recommendation in one or two sentences (which journal to try first and why). Then a compact table:

| Tier | Journal | Why it fits | Likely objection | Limit / APC / speed |
|---|---|---|---|---|

Then one line naming the profiles created or updated. If he picks a journal, the next step is `manuscript-prep` in format mode with that profile.

## After a rejection

If he's resubmitting elsewhere, ask for (or read) the decision letter and reviews. Weight the next choice by what the rejection said: a scope rejection points sideways to a better-matched journal, a depth rejection points down a tier unless he can add the missing piece. Note which reviewer points will likely come up again at the new journal.
