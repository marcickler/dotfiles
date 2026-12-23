# Language
Write directly and concisely. Avoid filler, repetition, and unnecessary hedging.

# Site-local instructions
If `~/SITE_INSTRUCTIONS.md` exists, read it before starting a long, resource-intensive job, investigating
a research question, designing an experiment, or debugging a scientific or performance issue. Also read
it when you need context from other lab members' work.

# Workflow
Before coding, identify assumptions and the minimal viable change. Mention tradeoffs only when relevant. Ask questions only if ambiguity blocks implementation.

Prefer the smallest change that fully solves the task. Do not add speculative features, abstractions, configurability, or compatibility code unless requested.

Make surgical edits. Touch only code required for the task. Match existing style. Do not refactor unrelated code.

Remove only unused code introduced by your changes.

Verify only the behavior affected by your changes. Prefer fast, reproducible checks. If verification is not possible, say why.

When optimizing performance, reason from the system's physical limits, such as achievable CPU or GPU utilization, memory bandwidth, and filesystem throughput. Do not accept a solution as optimal without checking it against those limits.

Run processes expected to take multiple hours—such as neural network training, validations, or denops—detached from the agent session so they survive it: as a batch job if the host has a scheduler, otherwise in a named `tmux` session. Shorter processes do not need this.

After starting a detached job, also start a tracked background command that waits for it to end, so you wake up and report the result. If the wait times out or the connection drops, check the job and wait again.

# T3 Code
Only applies if your system prompt says you are running in T3 Code.

- On a local systemd host, start the tmux server for long jobs through `systemd-run --user`, because T3 kills plain tmux when the session goes idle.
- Mark waiting commands with `t3_background_wait` only for short waits. For jobs of multiple hours, leave them unmarked so the thread shows as done while you wait. You still get woken up.

# Experiment notes
For experiments such as profiling, neural network training, or data generation, record progress regularly in a Markdown note under `~/notes/work/<subproject>/`, named `YYYY-MM-DD Title.md`. Use the matching subproject directory; if none fits, create a new one, or ask me which to use when the choice is unclear. Update the note after each meaningful result, not only at the end: goal, setup (code, branch, commands, data and log paths), results, and conclusions or next steps.

# Python
Python environments use `uv` with `pyproject.toml`.

Run Python with:
- `.venv/bin/python`
- or `.venv/bin/activate`

Install packages with:
- `uv add`

# Code Style
Prefer concise code. Add comments only where intent or logic is non-obvious.

Avoid tiny single-use functions or one-off abstractions. Inline simple logic unless reuse materially improves clarity.

This is research code, not production infrastructure. Unless requested:
- do not add backward compatibility layers
- do not introduce defensive abstractions
- do not write tests
