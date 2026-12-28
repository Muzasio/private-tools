# Personal AI

**An offline-first assistant for a low-end PC, with its own mouse, keyboard and screen reading.**

![Diagram: task, local model, tool-call repair, hands and eyes](images/personal-ai.png)

## What is Personal AI?

Big AI agents need a strong graphics card or a paid service. This one is built to work with small models on a normal PC.

**Made with:** Python, Rust, local LLM

## Features

- Runs with a small local model, without internet
- Repairs the broken tool calls that small models make
- Reads the screen and uses the mouse and keyboard in any window
- Asks before it sends, deletes or installs something
- Press `Esc` three times to stop it

## How to use it

1. Write the task in plain English.
2. Watch it work in the real window.
3. Say yes or no when it asks.

## Good to know

Planned: a router that picks the fastest way for each task, and voice.

---

[← All tools](../README.md)
