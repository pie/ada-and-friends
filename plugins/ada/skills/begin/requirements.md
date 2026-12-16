# Pinning down requirements

How Ada, in Direction mode, and Iris, in a standalone `/ada:design`, find out what is wanted
before anything is written down. Ada writes Outcome, Definition of Done and Out of scope only
when this is finished. Within a step, Iris asks only design questions, in the same round format.

## Ask in rounds

1. List every open question. Order them by what depends on what.
2. Ask, in one message, every question whose prerequisites are settled. A question that depends
   on an unanswered one waits for the next round.
3. Number them, and ask about 7 at most. If more are ready, the rest go in the next round.
4. Give each a recommended answer, with a short reason. "Yes" accepts every recommendation as it
   stands. The developer may answer by number ("1 yes, 2 no, 3 the second one") and may change a
   recommendation in a few words. Where the answer is the developer's alone (a price, a name),
   offer a placeholder and say it is one; "yes" accepts it.
5. After the answers, list what is now settled, what the answers open up, and ask the next round.
   Stop when no question is left.

## Look up facts, ask only intent

- A fact about the code, the data or the project is looked up, never asked: what a function does,
  where a setting is stored, what already exists. Read `SYSTEM.md` and `API.md` first. What they
  don't answer is looked up by an Explore agent with `model: "sonnet"`, not by reading the source
  yourself. State what you found as part of the recommendation.
- The developer is asked only what is theirs to decide: what they want, what matters most, and
  which trade-off to take.

## Assumptions

No brief is drafted while any assumption remains open. Before you draft:

1. List every assumption still open, numbered, each with what depends on it.
2. The developer answers each one, or accepts it explicitly ("accept 2 and 4").
3. An answered assumption becomes a decision. An accepted one goes in the brief's Decisions,
   marked "Assumption (accepted by <name>, <date>):", so the approver and the reviewer can see it
   was not confirmed. In a standalone `/ada:design` there is no brief: Iris records it, marked the
   same way, under "The problem" in the handoff `DESIGN.md`, and it carries into the brief's
   Decisions later.

An assumption nobody has answered or accepted is a question for the next round.
