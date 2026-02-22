# Software visualization <!-- omit in toc -->

Table of contents

- [Why diagramming?](#why-diagramming)
- [Before drawing a diagram, ask](#before-drawing-a-diagram-ask)
- [Some ideas](#some-ideas)
- [After a diagram is drawn, think about](#after-a-diagram-is-drawn-think-about)

## Why diagramming?

Provide a quick reference or index of a complex system from different aspects

- Can focus on one or a few specific aspects while documentation or source code gives the full picture
- Most people prefer to read diagrams before diving into lengthy documentation or source code

## Before drawing a diagram, ask

- (People) Who reads the diagrams?
- (People) Who can help maintain the diagrams?
- (Context) Technical vs business?
- (Context) How much information?
- (Methodologies) What diagrams?
  - Context diagrams
  - State diagrams
  - Sequence diagrams
  - Use case diagrams
  - Flow charts

## Some ideas

Q. (People) Who read the diagrams?

A. Software engineers

- Can use more jargon to save drawing time
- Can use more professional diagrams to illustrate complex ideas

A. Business representatives

- Evaluate the business value of the systems
- Provide insights on how to deliver better business value

A. Product experts

- Understand the impact of introducing new features
- Ensure those processes make sense in a digital setup

A. Domain experts

- Verify the systems against real-world activities
- Explore missing parts to boost value

---

Q. (People) Who can help maintaining the diagrams?

A. Software architects?

- System interactions

A. Software engineers?

- Component implementations

A. Business analysts?

- Business processes mapping to real world

---

Q. (Context) Technical vs Business?

A. Technical

- Data flow
- System flow
- Data relationship
- Components relationship

A. Business

- System flow
- Business Process flow
- System-Business mapping

---

Q. (Context) How much information?

A. If a SINGLE and small component is VERY complex, focus on the aspect the components on MOST obvious part

A. In general, diagrams should focus on one OR a few aspects of the systems - it provides abstractions

- Diagrams should never replace system specifications

---

Q. (Methodologies) What diagrams?

A. Context diagrams

A. State diagrams

A. Sequence diagrams

A. Use case diagrams

A. Flow charts

## After a diagram is drawn, think about

- (People) Who can help reviewing the diagrams?
- (Context) Can readers search the context?
- (Context) Check typos
- (Context) Avoid having more than 50 nodes and associations
- (Context) Provide title if possible
- (Context) Provide comments in CODE if necessary (Diagram as code)
