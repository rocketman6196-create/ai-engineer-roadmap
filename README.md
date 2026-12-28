# Build-first AI engineer path

A free, step-by-step path into AI engineering. It shows one step at a time: watch a short lesson, try something small, press Done, and the next step opens.

**Live site:** https://rocketman6196-create.github.io/ai-engineer-roadmap/

- A Python stage (skippable) and 14 main stages: 64 core lessons, plus a project and a self-check in every stage
- 62 optional lessons in the "All stages" view
- Covers fine-tuning a small model in Google Colab, building agents by hand and in LangGraph, and deploying with FastAPI, SQL, React, Docker, AWS and CI/CD
- Works on phones, in light and dark mode

Progress is stored in your own browser. There are no accounts and no tracking.

## How it is made

One `index.html` file with plain HTML, CSS and JavaScript, and no build step. The lessons are the JSON block with `id="data"`. In each lesson, `n` is the name, `d` the explanation, `t` the task, `v` the YouTube video ID (with a start time if needed), `ch` the channel, `m` the length in minutes and `y` the year. Some lessons also have a warning (`w`) or a note about older code (`o`).

To run it, open `index.html` in a browser.

## Credits

Written with Claude. All linked videos belong to their creators.
