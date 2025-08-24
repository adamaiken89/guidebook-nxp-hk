# A short note on Cursor <!-- omit in toc -->

## What is Cursor?

[Cursor](https://www.cursor.com) is a code editor built on VS Code with AI. You can have Cursor generate code from simple instructions.

Be careful!\
It is a VERY new tool. Today is 23 February 2026 and the version is `2.5.17`.

## What it can do

Nearly everything VS Code could offer, and a couple of code generation & execution tools

- Tab
  **Code Completion**

- Chat
  - **Code Reasoning**
  - Three modes
    - Ask Mode
    - **Agent Mode**
    - Custom Mode

- Composer
  - **Code Generation**
  - **Test Generation**
  - **Command Execution**

![Do it yourself!](cursor-do-it-yourself.png)

## What is Agent mode

Agent Mode in Cursor is an advanced AI feature that allows the AI to take more proactive actions in your codebase. When enabled, the AI can:

- Make direct edits to your code
- Navigate through your codebase
- Search for relevant information
- Execute terminal commands (with your approval)
- Create new files and modify existing ones
- Help debug issues by analyzing code and suggesting fixes

This mode is particularly useful for complex tasks that require multiple steps or deep understanding of your codebase.

## Refine the answer by context

Cursor's AI is designed to provide context-aware responses by:

- Define rules & instructions in `.rules/*.mdc`

## What is MCP

[MCP](https://modelcontextprotocol.io) (Model Context Protocol) is an open protocol. LLMs that support MCP can interact with **services** and **data sources** that support MCP

Therefore, we can ask Cursor to perform tasks automatically & autonomously. What we need to do is provide **GOOD context**

## Improvement

MCP does not support Authentication natively\
We need to work on it separately (e.g. playwright?)

## Danger zone

You can try `auto-run mode` aka yolo mode

## Alternatives

- **VS Code + GitHub Copilot**
  - VS Code with GitHub Copilot: Microsoft’s AI pair programmer

## Reference

- [Cursor told me I should learn coding instead of asking it to generate it](https://forum.cursor.com/t/cursor-told-me-i-should-learn-coding-instead-of-asking-it-to-generate-it-limit-of-800-locs/61132)
