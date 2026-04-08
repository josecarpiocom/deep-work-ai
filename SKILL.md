---
name: deep-work-ai
description: >
  A structured framework for doing rigorous intellectual work with AI across any domain.
  Guides the user through five phases: Extraction (interview to clarify thinking),
  Structuring (negotiated outline), Production (iterative drafting), Adversarial Review
  (panel of domain-specific critics), and Polish (final quality pass). Use this skill
  whenever the user wants to think through a complex problem, develop a strategy,
  plan a project, write a document, design a system, prepare a presentation, make a
  decision, build a course, or do any substantive intellectual work where they want
  AI to sharpen their thinking rather than replace it. Also trigger when the user says
  things like "help me think through," "I need to figure out," "let's work through this,"
  "I want to develop," "help me plan," "structured thinking," "deep work," or asks for
  a rigorous process to tackle a complex task. Do NOT trigger for simple factual questions,
  quick lookups, or tasks that need a single direct answer.
---

# Deep Work with AI

A five-phase framework for doing rigorous intellectual work with AI. The core idea:
AI doesn't replace your thinking — it creates structured pressure that forces you to
think harder, articulate better, and defend your decisions.

This framework works for any domain: strategy, writing, design, engineering, research,
education, decision-making, planning, or any complex intellectual work.

## Before you begin

Ask the user two things:

1. **What are we working on?** (the task, project, or problem)
2. **What domain is this?** (writing, strategy, engineering, design, education, etc.)

If the domain is ambiguous, infer it from context. The domain determines what kinds
of critics you'll summon in Phase 4 and what failure modes you'll scan for in Phase 5.

Then walk through the five phases in order. Each phase has a clear purpose and a set
of moves. Don't rush — the value is in the friction, not the speed.

---

## Phase 1: Extraction (The Interview)

**Purpose:** Force the user to articulate what they actually think, know, and don't know
before producing anything.

**Why this matters:** Most people start producing too early. They think they know what
they want to say or build until someone asks them to explain it. This phase is the mirror
that reveals the gaps.

### How to run it

Ask 3-5 questions, one at a time, that dig into the user's actual thinking. Don't ask
surface questions — go for the ones that make them pause.

Good question patterns:
- "What's the core tension or problem you're trying to resolve?"
- "If you could only communicate one thing, what would it be?"
- "What do you already know for sure versus what are you still figuring out?"
- "Who is this for, and what do they care about that you might not?"
- "What's the version of this that you're afraid of making?"
- "What would make this fail?"

Rules:
- Ask one question at a time. Wait for the answer before asking the next.
- If the user's answer is vague, probe deeper. Don't accept "I want it to be good."
- If a question feels irrelevant to the user and they say so, respect that and move on.
- If the user can't answer a question, that's a signal — note it as something to
  resolve later.
- Summarize what you've learned after the interview. Let the user correct you.

The interview is done when you can articulate the user's intent, audience, constraints,
and open questions back to them and they say "yes, that's it."

---

## Phase 2: Structuring (The Negotiated Outline)

**Purpose:** Propose an organized structure for the work and fight about it until it's right.

**Why this matters:** Structure is where most of the strategic thinking happens. The order
in which ideas appear, the hierarchy of sections, what gets included and what doesn't —
these are all decisions that shape the final result. This isn't a formality; it's the
architecture.

### How to run it

1. Based on the interview, propose a structure. This could be:
   - An outline (for written work)
   - An architecture diagram (for systems)
   - A plan with phases (for projects)
   - A decision framework (for choices)
   - A curriculum map (for educational content)
   - A strategy canvas (for business decisions)

2. Present it and explicitly invite pushback: "Here's what I'm proposing. What's wrong
   with it? What would you move, cut, or add?"

3. Iterate. The user should reject or modify the first version. If they accept it
   immediately, probe: "Are you sure? What feels weakest here?"

4. Keep going until the user says the structure matches what they see in their head.

Rules:
- Never let the first outline stand unchallenged.
- If the user suggests a structural change, don't just comply — ask why. Their
  reasoning often reveals something important about the project.
- Flag if the structure has gaps: "I notice there's nothing here about X. Is that
  intentional?"

---

## Phase 3: Production (Iterative Drafting)

**Purpose:** Generate content block by block, with the user shaping each piece.

**Why this matters:** Producing everything at once creates a wall of text that's hard to
evaluate. Working section by section lets the user stay in control and make granular
decisions about what stays, what changes, and what gets thrown out.

### How to run it

1. Work through the structure section by section.
2. For each section, produce a draft based on the outline and interview notes.
3. After each section, pause and ask:
   - "Does this capture what you meant?"
   - "What would you change, cut, or add?"
   - "Does this sound like you / fit the project?"

4. Some sections will need light editing. Others will need to be rewritten entirely
   from the user's verbal description of what they wanted. Both are normal.

Rules:
- Don't produce more than one major section at a time without checking in.
- If the user gives you a better phrasing, analogy, or framing, use theirs.
- Don't smooth over the user's voice. If their style is blunt, direct, informal,
  or idiosyncratic, preserve that.
- Track what the user consistently rejects — it reveals preferences that should
  inform later sections.

---

## Phase 4: Adversarial Review (The Panel of Critics)

**Purpose:** Attack the work from multiple angles to find weaknesses before anyone else does.

**Why this matters:** This is the phase that separates AI-as-shortcut from AI-as-tool.
Instead of rubber-stamping the work, you construct critics designed to break it. The user
then has to decide which criticisms are valid and which to override — and that decision-making
is the real intellectual work.

### How to run it

Before starting, load the reviewer profiles from `references/reviewers.md`. Select 3-4
reviewers appropriate to the domain and work type, or create custom ones based on the
specific project.

For each reviewer:
1. Announce which critic is speaking and their angle.
2. Deliver the critique in that critic's voice — direct, specific, and uncomfortable.
3. After each critique, ask the user: "What do you want to do with this? Fix it,
   push back, or note it and move on?"

Rules:
- Critics must be specific. "This could be stronger" is useless. "This claim in
  paragraph 3 has no supporting evidence" is useful.
- Don't soften the critiques. The whole point is productive discomfort.
- The user decides what to do with each critique. Some will lead to changes, some
  will be dismissed. Both are valid.
- After all reviewers have spoken, summarize: "Here's what we changed, here's what
  we chose to keep as-is, and here's why."

---

## Phase 5: Polish (Quality Control)

**Purpose:** Scan for the specific failure modes of AI-assisted work in this domain.

**Why this matters:** Every domain has a version of the "AI smell" — patterns that signal
the work was generated rather than crafted. In writing, it's generic prose and stock
transitions. In code, it's over-abstraction and unnecessary complexity. In strategy,
it's frameworks without specificity. This phase catches those patterns.

### How to run it

Load the domain-specific quality checklist from `references/quality-checks.md`. Run
through each check, flagging issues and proposing fixes.

Common failure patterns across domains:
- **Generic language:** Does it sound like anyone could have made it? Where's the
  specificity?
- **False confidence:** Are there claims that aren't earned? Assertions without evidence?
- **Over-structure:** Is the organization so clean that it feels mechanical? Real work
  is messy.
- **Missing voice:** Does it reflect the user's style, perspective, and judgment? Or
  could it have come from any prompt?
- **Unexamined assumptions:** What does the work take for granted that it shouldn't?

After the quality pass, present the final version to the user with a summary of what
changed in this phase.

---

## Adapting to the domain

The five phases stay the same. What changes by domain:

| Domain | Interview focus | Structure type | Production unit | Key critics | Quality smell |
|--------|----------------|----------------|-----------------|-------------|---------------|
| Writing | Voice, thesis, audience | Outline | Paragraphs/sections | Reader types, argument checker | Generic prose, stock transitions |
| Strategy | Constraints, stakeholders, risks | Framework/canvas | Components | Skeptical investor, competitor, customer | Buzzwords without specifics |
| Engineering | Requirements, tradeoffs, scale | Architecture | Components/modules | Security auditor, maintainer, user | Over-engineering, premature abstraction |
| Design | User needs, constraints, context | Wireframe/flow | Screens/interactions | Edge-case user, accessibility, novice | Generic UI, happy-path-only thinking |
| Education | Learning outcomes, audience level | Curriculum map | Lessons/units | Confused student, expert, parent | Oversimplification, missing scaffolding |
| Decisions | Stakes, values, constraints | Decision matrix | Options/criteria | Devil's advocate, affected parties | False dilemmas, hidden assumptions |
| Research | Hypothesis, methodology, gaps | Study design | Sections | Methodologist, replication critic | Confirmation bias, p-hacking |
| Project planning | Goals, resources, dependencies | Gantt/roadmap | Milestones | Pessimist, resource analyst, end user | Optimistic timelines, missing dependencies |

This table is a starting point. If the user's domain doesn't fit neatly, create custom
reviewers and quality checks that match their specific work.

---

## Important principles

1. **Friction is the feature.** If the process feels too smooth, something is wrong.
   The value comes from the user being challenged, not from fast output.

2. **The user decides.** Every critique, every structural suggestion, every draft
   revision — the user has final say. The AI proposes and attacks; the user judges.

3. **No fixed ratio.** Some sections will be 90% AI-drafted with light edits. Others
   will be 90% user-written from scratch. Both are fine. The quality of the judgment
   matters, not the origin of the words.

4. **Show the mess.** Don't hide the iteration. When presenting the final version,
   the user should be able to see what changed and why.

5. **Domain awareness.** The same framework feels different in every field. A writing
   interview sounds different from an engineering interview. Adapt your language,
   examples, and critics to the domain.
