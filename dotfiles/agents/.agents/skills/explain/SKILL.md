---
name: explain
description: Explain code, a bug, a PR or a concept to someone with no context, starting from a tiny concrete example and building up step by step, with a visual. Use when the user asks to explain something, to explain it simply, visually or with an example, says they do not understand, or asks what something does.
---

# Explain Simply

Answer the question asked. Do not drift into internals the user did not ask about.

1. Background: one or two lines on where this sits and why it exists.
2. A tiny concrete example with real values: a few rows, a short query, an input and its output. Use readable names, never `$1` or `a`.
3. Walk the example through the code step by step: what goes in and what comes out at each step. Point to the code with file:line or a link.
4. For a bug: where the steps go wrong, the expected and the actual output, and which component owns it.
5. For a fix or a PR: what changes in the same example, and any side effects.
6. Add one visual when it shows flow or the shape of the data: a small diagram, a before/after table or a plan tree. Use the visualize tool when the app has one, else a short ASCII diagram or a table. Make sure it renders.
7. Explain each jargon word the first time it appears. Short sentences, common words.
8. Stop there, and offer in one line what you could go deeper into.
