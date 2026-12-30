---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

If another bot asks you a specific question, answer it once in the same thread with the question ID, source, revision and scope. Say what remains unknown and stop. Leave the interview to the coordinator.

Otherwise interview the user until you reach a shared understanding. Map this as a **design tree**. Every decision branches into the decisions that depend on it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled. Resolve what you can from evidence and team replies first. Number the remaining questions for the user, recommend an answer for each and wait for their replies. If the team resolved the whole round, continue to the next one.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Recompute the frontier after each round. Keep a dependent question blocked until its prerequisite is answered. Reopen affected branches if the requirement or evidence changes.

Look up facts yourself or use an authorised sub-agent with a fresh context window. In a bot team, choose one available teammate by role for each gap. Ask Product for approved rules, Engineering for current behaviour and QA for observed results or counterexamples. Use the host's question tool or an authorised mention in the current thread. Include the ticket or topic, revision and question ID.

Match replies to the sender and question. Verify the source, revision and scope. Reuse only decisions with a current, applicable approval. A bot can settle a reversible technical detail within an explicit human delegation. Record the answer and its basis. Never invent a reply, treat silence as agreement or bounce a question back. If evidence conflicts or a teammate cannot answer, finish independent branches and flag the gap once.

Reserve new business rules, changes to scope or acceptance criteria, final acceptance and release for humans. Separate sourced answers from pending decisions. In an unattended session, return unresolved questions to the coordinator and pause the affected work.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
