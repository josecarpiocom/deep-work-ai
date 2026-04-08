# Quality Checks by Domain

These are the failure modes specific to AI-assisted work in each domain. Use them
in Phase 5 (Polish) to catch patterns that signal "generated, not crafted."

---

## Universal Checks (apply to all domains)

- [ ] **Generic language:** Replace any phrase that could appear in anyone's work with
  something specific to this project, this user, this context.
- [ ] **Unearned confidence:** Flag assertions stated as fact without evidence or
  reasoning. Either add support or soften the claim.
- [ ] **Mechanical structure:** If the organization feels like a template, roughen it.
  Real work has asymmetry — not every section needs to be the same length or follow
  the same pattern.
- [ ] **Missing perspective:** Whose viewpoint is absent? What hasn't been considered?
- [ ] **Repetition:** Scan for ideas that appear twice in different words. Cut one.
- [ ] **Vague conclusions:** Does the ending say something specific, or is it a platitude?
  "In conclusion, this is important" is not a conclusion.

---

## Writing Checks

- [ ] **AI-pattern words:** Flag "delve," "leverage," "utilize," "in terms of,"
  "it's important to note," "here's the thing," "at the end of the day."
- [ ] **Correlative constructions:** "Not only X, but also Y" is an AI tell. Rewrite.
- [ ] **Stock transitions:** "That said," "Moreover," "Furthermore," "In this context."
  Replace with transitions that carry meaning.
- [ ] **Symmetrical lists:** If every bullet point is the same length and structure,
  vary them. Real writers don't write in perfect parallel.
- [ ] **Voice match:** Read three sentences aloud. Do they sound like the user or like
  a press release?
- [ ] **Formatting consistency:** Check house style (em dashes, commas, numerals, etc.).

---

## Strategy & Business Checks

- [ ] **Buzzword density:** Flag "synergy," "leverage," "ecosystem," "paradigm shift,"
  "move the needle," "low-hanging fruit" unless used with sharp specificity.
- [ ] **Framework without content:** Is the strategy a set of boxes and arrows with no
  concrete actions? Add specifics: who does what, by when, with what resources.
- [ ] **Optimism bias:** Check every projection. Where's the downside scenario?
- [ ] **Competitor blindness:** Does the strategy assume competitors won't react?
- [ ] **Metric vagueness:** "Improve customer satisfaction" is not a metric. What's
  the number, the baseline, the target?

---

## Engineering & Technical Checks

- [ ] **Over-abstraction:** Are there layers of abstraction that don't serve a purpose?
  Would a simpler design work?
- [ ] **Missing error handling:** What happens when things go wrong? Are edge cases covered?
- [ ] **Premature optimization:** Is the design solving for scale it doesn't have yet?
- [ ] **Documentation gaps:** Could a new team member understand why this design decision
  was made?
- [ ] **Dependency bloat:** Are there dependencies that could be avoided?
- [ ] **Happy path only:** Does the design account for failures, timeouts, invalid inputs?

---

## Design Checks

- [ ] **Happy path blindness:** The prototype works perfectly... for the ideal user with
  perfect data on a perfect day. What about everyone else?
- [ ] **Consistency:** Do similar actions look and behave the same across the design?
- [ ] **Accessibility:** Color contrast, screen reader support, keyboard navigation,
  text sizing.
- [ ] **Copy quality:** Is the UI text clear, concise, and human? No "An error has occurred."
- [ ] **Empty states:** What does the user see before they have data? After they delete
  everything?

---

## Education Checks

- [ ] **Curse of knowledge:** Are you assuming the learner knows things they don't?
- [ ] **Missing scaffolding:** Does each concept build on the previous one with clear
  connections?
- [ ] **Assessment alignment:** Do the exercises actually test the stated learning
  outcomes?
- [ ] **Engagement traps:** Is it informative but boring? Where could a question, example,
  or activity break up the lecture?
- [ ] **Accuracy vs. simplification:** Has simplifying for the audience introduced errors?

---

## Research Checks

- [ ] **Confirmation bias:** Does the analysis only look at evidence supporting the
  hypothesis?
- [ ] **Methodological transparency:** Could someone replicate this work from the
  description alone?
- [ ] **Statistical rigor:** Are the methods appropriate for the data? Are limitations
  acknowledged?
- [ ] **Literature gaps:** Are there important prior studies being ignored?
- [ ] **Overgeneralization:** Do the conclusions stay within the bounds of what the
  data actually shows?

---

## Decision-Making Checks

- [ ] **False dilemma:** Are there really only two options, or have alternatives been
  artificially excluded?
- [ ] **Anchoring:** Is the first option getting undue weight just because it was
  considered first?
- [ ] **Reversibility:** Which decisions are one-way doors and which are two-way?
  Are we treating them differently?
- [ ] **Hidden assumptions:** What does each option assume about the future? Are those
  assumptions reasonable?
- [ ] **Stakeholder impact:** Who benefits, who loses, and who hasn't been asked?

---

## How to use this checklist

1. Select the universal checks plus the domain-specific set.
2. Run through each check against the final draft/design/plan.
3. For each issue found, propose a specific fix — not just "this needs work."
4. Present findings to the user with the fix alongside the problem.
5. Let the user decide which fixes to accept. Not every issue needs to be resolved;
   some are conscious tradeoffs.
