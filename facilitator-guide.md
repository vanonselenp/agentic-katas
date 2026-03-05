# Agentic Katas — Facilitator Guide

## Session At a Glance

**Duration:** 90 minutes
**Format:** Solo, with facilitated checkpoints
**Goal:** Teach the *encoding* mindset for agentic coding — using AI as a thinking partner, not an autocomplete engine.

---

## The Thesis

The difference between autocomplete and encoding:

- **Autocomplete:** "Build me a server in TypeScript that does X." The engineer already decided the language, the approach, and the architecture. The AI is a fast typist.
- **Encoding:** "I need to solve this problem. What are my options? What are the tradeoffs?" The engineer uses the AI to explore the problem space, make informed decisions, and *then* build — with the AI as a collaborator who understands the plan.

Everything in this session is designed to make that contrast visible.

---

## Choosing a Kata

The `Katas/` directory contains several briefs, each presenting a different technical challenge. All katas share the same structure: a core problem, deliberate ambiguity in the requirements, a privacy constraint, and an extra credit extension.

You can either:
- **Assign the same kata to everyone** — makes the retro richer because people can compare approaches to the same problem.
- **Let participants choose** — works well with mixed experience levels or repeat sessions. People who've done one kata before can try a different one.

For a first session, assigning a single kata is recommended.

---

## Before the Session

- Ensure all participants have access to at least one agentic coding tool (Claude Code, GitHub Copilot in agent mode, Cursor, Windsurf, etc.)
- Ensure participants can install packages and run services on their machines.
- Print or share the **Participant Guide** and the **kata brief** ahead of time, or distribute at the start.
- Have a way to see participants' screens (in-person: walk around; remote: ask for screen shares at checkpoints).

---

## Session Flow

### Opening — Set the Frame (5 minutes)

**What to say:**

> Today we're going to build something. But the thing you're building is not the point. The *process* you use to build it is the point.
>
> Most of us use AI coding tools as autocomplete — we know what we want, we start typing, and we let the AI finish the sentence. Today I want you to try something different. I want you to use your AI tool as a *thinking partner*. Have a conversation with it. Ask it questions before you write a single line of code.
>
> One specific rule: **you are not allowed to choose a programming language or framework until you've had a conversation with your AI tool about what the best approach is.** You need to be able to justify your choice. If that conversation leads you somewhere unfamiliar — Python, Go, Rust, whatever — that's fine. The AI is going to help you build it regardless.

Hand out the kata brief and the Participant Guide.

---

### Phase 1 — Explore and Plan (15–20 minutes)

**What participants should be doing:**

- Reading the kata brief
- Having a conversation with their AI tool to understand the problem space
- Asking the AI to compare approaches, libraries, languages
- Identifying ambiguities and gaps in the requirements
- Producing a plan or spec (can be a markdown doc, can be notes in their agents.md, can be a conversation summary)

**What to watch for:**

- People who skip this phase and jump straight to coding — gently redirect them. "What language did you pick? Why? What did the AI say when you asked about alternatives?"
- People who ask the AI to *write the spec for them* without engaging with it — the AI should be a conversation partner, not a document generator.
- People who are stuck on the language question — this is good, encourage them to sit with it and have the AI walk them through tradeoffs.

**What you want to see:**

- Conversations where the participant asks "What are the best libraries for this?" or "Compare approach A vs approach B for this use case"
- Questions about the ambiguous requirements: "What does 'quickly' mean? What latency target should I aim for?" or "What formats and sizes should I support?"
- A written plan or spec before any code exists

**Checkpoint at ~15 minutes:**

Ask 2–3 people to briefly share what language/approach they chose and why. This takes 2–3 minutes total and creates useful cross-pollination. Don't evaluate — just make the diversity of approaches visible.

---

### Phase 2 — Set Up the Workspace (5–10 minutes)

**What participants should be doing:**

- Creating their project scaffold
- Writing an `agents.md` / `CLAUDE.md` / `.github/copilot-instructions.md` (whatever their tool uses)
- Putting their plan and context into the workspace so the AI agent has what it needs

**What to say at this transition:**

> Before you start building, take five minutes to set up your workspace. Write an agents.md or equivalent file for your tool. Put your plan in there. Tell the AI what you're building, what libraries you're using, what the constraints are. Think of it as onboarding a new team member — the more context you give them upfront, the less you have to correct later.

**What to watch for:**

- People who skip the agents.md — point out that they're going to spend time later repeating context to the AI that they could have written once.
- People who write a one-liner agents.md ("Build the app") vs people who include their plan, library choices, privacy constraints, error handling expectations — the difference in AI output quality will be dramatic.

---

### Phase 3 — Build (30–40 minutes)

**What participants should be doing:**

- Using their agentic coding tool to implement the service
- Testing as they go
- Iterating with the AI when things don't work

**What to watch for:**

- People reverting to autocomplete mode — just tab-completing line by line instead of giving the AI larger tasks with context.
- People who hit a wall and don't think to ask the AI for help debugging — the tool is right there.
- People who blindly accept AI output without reading it — especially around privacy requirements (is the AI writing files to disk? logging sensitive data?).
- People who are fighting an unfamiliar language — this is expected and fine, but if someone is completely stuck at 35 minutes, offer a nudge: "Ask your AI to help you debug what's going wrong" or "Ask it to explain the error."

**Soft checkpoint at ~25 minutes into this phase:**

Walk around (or ask in chat): "Has anyone got a working endpoint yet? Anyone stuck?" This isn't to pressure people — it's to identify who might need a nudge and to create a moment where people can see where others are at.

**No bailout baseline needed:** The point is the process, and someone who has a half-working service but had a great exploration and planning phase has learned more than someone who speedran a working endpoint by dictating code to their AI.

---

### Phase 4 — Verify and Polish (10 minutes)

**What to say:**

> Take the last ten minutes to test your service properly. Try real input. Try edge cases — whatever makes sense for the kata. Ask your AI to help you write a quick test script or curl command. Check whether you're actually meeting the privacy requirement — is anything being written to disk that shouldn't be?

**What to watch for:**

- People discovering bugs — good! This is where the spec-first approach pays off (or where its absence hurts).
- People asking the AI to generate test cases — excellent, this is encoding.
- People realizing they missed a requirement — also good, this is a learning moment for the retro.

---

### Phase 5 — Retro (15 minutes)

This is the most important part of the session. Without it, people walk away thinking "I built a thing" instead of "I learned a process."

**Facilitation approach:**

Go around the room (or ask for volunteers if the group is large). Each person shares briefly. Keep it moving — 1–2 minutes per person max.

**Prompts to use (pick 2–3, not all):**

- "What was the first thing you asked your AI tool? Looking back, was that the right first question?"
- "What language/framework did you end up with, and how did you get there?"
- "Where did the AI save you the most time?"
- "Where did the AI lead you astray, or where did you have to push back on its suggestion?"
- "If you ran this exercise again from scratch, what would you do differently in the first 10 minutes?"
- "Did your agents.md / workspace setup make a noticeable difference? How?"
- "Did anyone discover a gap in the requirements? How did you handle it?"

**What you're listening for:**

- Stories that illustrate the encoding vs autocomplete distinction — highlight these explicitly. "Notice how X spent time upfront exploring with the AI, and that's why the extension would have been straightforward for them."
- Surprise at how effective (or ineffective) the agents.md was.
- Moments where the AI's suggestion was *better* than what the engineer would have chosen on their own — this builds trust in the process.
- Moments where the AI was wrong and the engineer caught it — this builds healthy skepticism.

**Closing message:**

> The process you used today — explore, plan, set up context, build, verify — that's the loop. What you built doesn't matter. The loop matters. Next time you pick up a ticket, try starting with a conversation instead of a cursor.

---

### Extra Credit (mention but don't run)

For anyone who finished early or wants to continue on their own time:

> If you want to take this further, every kata brief has an extra credit section — a harder extension of the problem. That's a great excuse to run through the entire explore-plan-build loop again. The people who did Phase 1 well will find this much easier.

---

## Running Multiple Sessions

This collection is designed for repeat use. Some options:

- **Same group, new kata:** Run the same format with a different kata brief. The process should feel more natural the second time.
- **Kata rotation:** In a larger group, assign different katas to different people. The retro becomes about comparing how different problems benefited from the same process.
- **Pairing:** Have two people share a session with one agentic tool. One drives the AI conversation, one reviews and questions. Swap halfway.

---

## Common Failure Modes (and How to Redirect)

| What you see | What to say |
|---|---|
| Someone starts coding immediately in their default language | "Hold on — have you talked to your AI about what the best approach might be? You might be right, but I want you to have that conversation first." |
| Someone asks the AI to "build the whole thing" in one prompt | "That's a big ask. What if you break it down — start by asking it to help you choose the right library, then ask it to help you design the API, then build piece by piece?" |
| Someone is stuck and frustrated | "What does your AI say when you paste the error? Have you tried asking it to explain what's going wrong?" |
| Someone's agents.md is empty or minimal | "Imagine you're onboarding a contractor. Would you send them a one-line brief, or would you give them context about the project, the tech choices, the constraints?" |
| Someone finishes very quickly | "Nice! Walk me through your privacy implementation. Now — what would it take to tackle the extra credit extension?" |
| Someone is paralyzed by language choice | "There's no wrong answer here. Pick the one your AI made the best case for and commit. You can always pivot." |

---

## Notes

- The deliberately ambiguous requirements in each brief ("quickly", "reasonable time", "production quality") are intentional. Don't clarify them if asked — redirect to "What does your AI think that should mean?"
- The language-agnostic rule will be uncomfortable for some. That's the point. Stay firm on it.
- You'll see a diversity of approaches — different languages, different libraries, different architectures. The diversity makes the retro richer.
- The session teaches a repeatable process, not a specific technology. Reinforce this throughout.
