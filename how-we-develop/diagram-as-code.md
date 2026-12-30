# Diagram as code <!-- omit in toc -->

Table of contents

- [Choice of toolings](#choice-of-toolings)
- [Advanced use of Mermaid themes](#advanced-use-of-mermaid-themes)
- [Legends](#legends)
  - [Flowcharts](#flowcharts)
- [Shapes](#shapes)
  - [Remarks](#remarks)
- [Edges](#edges)
  - [Style](#style)
- [Reference](#reference)

For compatibility and auditing reasons, we draw our diagrams as code.

## Choice of toolings

- [MermaidJS](https://mermaid.js.org) – C4 diagrams and ERD; GitHub supports preview
- [PlantUML](https://plantuml.com) – More flexible layout and advanced diagrams
- [Structurizr DSL](https://structurizr.com)
- [mermerd](https://github.com/KarnerTh/mermerd) – ERD from database

  Replace USERNAME, PASSWORD, PATH, and DATABASE with your own values. For example:

  ```bash
  ./mermerd \
    --useAllTables \
    --schema public \
    --outputFileName "erd.mmd" \
    --connectionString "postgresql://{USERNAME}:{PASSWORD}@{PATH}/{DATABASE}"
  ```

## Advanced use of Mermaid themes

- Themes
  - Default – Good in most cases
  - Base – For customization
  - Dark – Good for dark mode
  - Forest – Green gradient palette
  - Neutral – Printing on paper

## Legends

### Flowcharts

- Directions
  - LR (->)
  - RL (<-)
  - TB (v)
  - BT (^)

## Shapes

```markdown
---
title: Typical Use of Shapes
---

flowchart
  rectangle[Process]
  diamond{Decision}
  stadium([Start or End Point])
  circle((Shortcut to<br />another<br />flowchart))

  parallelogram[/Input or output of data/]
  subroutine[[Refer to<br />another flowchart]]
  roundedRectangle(Alternate Process)
  hexagon{{Alternate Decision}}

  rectangle ~~~ parallelogram
  diamond ~~~ subroutine
  stadium ~~~ roundedRectangle
  circle ~~~ hexagon
```

```mermaid
---
title: Typical Use of Shapes
---
flowchart
  rectangle[Process]
  diamond{Decision}
  stadium([Start or End Point])
  circle((Shortcut to<br />another<br />flowchart))

  parallelogram[/Input or output of data/]
  subroutine[[Refer to<br />another flowchart]]
  roundedRectangle(Alternate Process)
  hexagon{{Alternate Decision}}

  rectangle ~~~ parallelogram
  diamond ~~~ subroutine
  stadium ~~~ roundedRectangle
  circle ~~~ hexagon
```

### Remarks

- **Diamond**: Keep the text short
- **Rounded Rectangle**: Dashed edge to the shape
- **Hexagon**: Alternate shape for decision
  - A longer text is provided

## Edges

```markdown
---
title: Typical Use of Edges
---

flowchart
  C --> C1 & C2 --> A %% Chaining & Cross Mapping
  A --> B1 %% arrow, data / process flow
  A -.-> B2 %% dash, optional
  A --- B3 %% open, association between events
  A --x B4 %% not reachable
  A ~~~ B5 %% positioning, hidden
  A <--> B6 %% bidirectional, save space
  A ==> B7 %% thicker version, major flow
  A ---> B8 %% longer edge
```

```mermaid
---
title: Typical Use of Edges
---
flowchart
  C --> C1 & C2 --> A
  A --> B1
  A -.-> B2
  A --- B3
  A --x B4
  A ~~~ B5
  A <--> B6
  A ==> B7
  A ---> B8
```

```markdown
  A -->|go| B %% more flexible
  A --|go|--> B %% more natural
```

- Subgraph – Alternative to subroutine; represents something different from flowcharts

### Style

- For a small diagram, code it in the most efficient way
- For a large diagram (usually more than 15 nodes), manage your code structurally

```markdown
---
title: Flowchart on Support & Operation Escalation
---

%% 1. Events

%% start point / termination points
issue([Receive an issue])

%% process
support-ticket[Create a<br />Support Ticket]

%% decision
categorize{Categorize}

%% 2. Style
style ops-escalate fill:blue,color:#fff

%% 3. Associations
issue --> support-ticket
```

## Reference

- [Diagram as Code](https://blog.bytebytego.com/p/diagram-as-code)
- [The Official Guide to Mermaid.js](https://mermaid.js.org/landing)
- [Creating Software with Modern Diagramming Techniques](https://pragprog.com/titles/apdiag/creating-software-with-modern-diagramming-techniques)
