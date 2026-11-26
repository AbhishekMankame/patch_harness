## Patch Harness: Product Requirements Document
Author: Abhishek Mankame
Status: Draft v0.1 (work in progress)
Repo: patch-harness

### 1. Overview
Patch Harness is a free, local-first coding agent harness. Given a small buggy repository with a failing test, the agent reads the code, finds the fault, edits files and runs the tests until they pass or a step limit is reached. An evel suite scores every version of the harness on the same set of tasks, so improvements are measured instead of guessed.

### 2. Problem Statement
- Most agent demos show one successful run and say nothing about reliability.
- Small local models fail often, and it is rarely clear whether the cause is the model, the prompt, the tools, or the context.
- There is no simple, hackable way to run controlled experiments on context and harness design using only free resources.

### 3. Goals
1. Build a working bug-fixing agent that runs entirely on free resources like free-tier APIs or via Ollama.
2. Build an automated eval suite with a clear pass/fail definition per task.
3. Measure the effect of each harness change (context stratergy, tool design, step limits) on the pass rate.
4. Document the journey so it can be turned into blog posts and portfolio material.

### 4. Target Users

| User | What they need |
| ------------ | -------------- |
| Developers learning how coding agents work | A small, readable harness they can run locally and step through |
| Engineers experimenting with context and prompt stratergies | A fixed eval suite to measure whether a change actually helps |
| Open-source contributions | A simple way to add new buggy tasks and see how the agent handles them |

### 5. Scope
#### 5.1 MVP (v1)
- Agent loop with a configurable step limit
- Four tools: read a file, search the repo, edit a file, run the tests
- One model adapter for local Ollama
- Isolated execution of tests
- Eval runner with at least 5 buggy tasks
- A result table showing the baseline pass rate
- README with quickstart and architecture overview

#### 5.2 v1.x
- At least 3 context engineering experiments, each scired against the baseline
- Docker sandbox
- 20+ tasks with varied bug types
- Free-tier hosted model adapter as a fallback
- Per-run logs (trajectory) that can be inspected aftewards

#### 5.3 Later/Stretch
- Comparison of multiple models on the same suite
- A simple trajectory viewer

### 6. Functional Requirements
#### FR1: Agent loop
- The agent receives a task (repo path and a short problem description).
- On each step it decieds on one action, the harness executes it, and the result is fed back.
- The loop stops when the target tests pass, the step limit is reached, or the model signals it is done.
- Every step is recorded (action, result, tokens or characters used).

#### FR2: Tools
- Read: return file contents, with a size cap.
- Search: find where a symbol or string appears in the repo.
- Edit: apply a change to a file safely, and report clearly when the edit is invalid.
- Run tests: rin the test command and return a trimmed result.
- Tool errors must be returned to the model as readable messages, never crashed the loop.

#### FR3: Context management
- The harness decides what the model sees each step: task description, relevant files, recent history, latest test output.
- The stratergy must be swappable so experiments can compare versions.
- Context size must he bounded.

#### FR4: Model adapter
- One interface for talking to a model, with an Ollama implementation first.
- Model name and settings come from config, not hard-coded.

#### FR5: Sandbox
- Test execution must not touch anything outside the task folder.
- Each run starts from a clean copy of the task.
- Time limit per test run.

#### FR6: Eval runner
- Runs every task with a chosen model and harness version.
- A task counts as a solved only if the originally failing test passes and no previously passing test breaks.
- Outputs a summary (pass rate, steps used, time) and per-task logs.
- Results are saved so versions can be compared.

#### FR7: Task format
- Each task is a self-contained folder: small repo, one but, failing test, short description.
- Adding a task must not require changing harness code.

### 7. Non-Functional Requirements
- Cost: zero required spend.
- Hardware: must run on a laptop with 8 to 16 GB RAM using a small local model.
- Reproducibility: same task, model, and settings should give comparable results. Record the settings with every run.
- Readability: the core loop should be small enough to read in one sitting.
- Safety: the agent should never run arbitrary commands outside the sandbox.