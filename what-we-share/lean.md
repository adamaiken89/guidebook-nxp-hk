# Lean software development <!-- omit in toc -->

Table of contents

- [In short](#in-short)
- [What is waste](#what-is-waste)
- [Lean principles](#lean-principles)
- [Typical waste in software development](#typical-waste-in-software-development)
- [Practices (some are grouped into SCRUM)](#practices-some-are-grouped-into-scrum)
- [Opinion and clarification](#opinion-and-clarification)
- [Questions](#questions)
- [Reference](#reference)

## In short

- Everything should be just-in-time
- Eliminate waste (Muda, 無駄 in Japanese)
- There are many ways to practice lean; lean itself is more of a philosophy
- For a quick summary, see [Wikipedia](https://en.wikipedia.org/wiki/Lean_software_development)

## What is waste

- **Pure waste** – Anything that cannot add value for customers
- **Necessary waste** – Anything that cannot add value for customers but ensures our work has value

## Lean principles

1. Eliminate waste
2. Amplify learning
3. Decide as late as possible
4. Deliver as fast as possible
5. Empower the team
6. Build integrity in
7. Optimize the whole

## Typical waste in software development

1. Partially done work
   - Get things DONE
2. Extra features
   - Go with the verified ones
3. Relearning
   - Revisit and do small
4. Task switching
   - No multitasking
5. Waiting
   - Human waiting is a PURE waste
6. Handoffs
   - Let the actor find and solve the issues without extra people jump-ed in
7. Defects
   - Do better Quality Assurance, which is a necessary waste
8. Management activities
   - Avoid actively tracking the statuses

## Practices (some are grouped into SCRUM)

1. Eliminate waste (see above)
2. Value stream mapping
   - Visualize the software development process
3. Set-based development
   - Instead of a definite POINT-based commitment, try to provide a range for better coordination
4. Pull systems
   - NO HARD schedule
5. Queueing theory
6. Motivation
7. Measurements
   - Local measurement and then local optimization
8. Test-driven development

## Opinion and clarification

- Human waiting is one of the most expensive forms of waste; people practising lean try to keep people busy
- Cycle time is used; slack time is needed to review and improve the process
- Measurements and metrics are important indicators; they expose:

  - Overburden
  - Scope change
  - Low velocity
  - Poor quality

  - Always review these at the end of each cycle

- Deciding later does not mean doing an MVP; quality stays high. We deliver only the features customers want at that moment

## Questions

- Just-In-Time to prevent `overproduction` is GOOD. How about `under-production`?
  - Need to align
- Eliminate waste is the core concept on Lean, but who to execute?
- In practice we expect a lot of work to be necessary waste. That is why we do it.
  - How to figure out those are actually PURE waste?
- The stakeholder can delay the decision-making ONLY IF the system is FLEXIBLE. Flexibility introduces complexity.
  - Who and by What to decide?

## Reference

- [Lean Software Development: An Agile Toolkit](https://www.oreilly.com/library/view/lean-software-development/0321150783)
