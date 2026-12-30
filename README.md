<!-- Autonomous Loop — white-label. No personal or company identifiers in this file by design. -->

<p align="center">
  <img src="assets/hero.svg" alt="Autonomous Loop" width="100%">
</p>

<h1 align="center">🛰️ Autonomous Loop</h1>

When several recurring jobs compete for limited time, use past results to choose which one to run next. The scheduler gives productive jobs more turns and still revisits the alternatives.

## How should 20 turns be divided between two jobs?

The offline example allows 20 runs and supplies two tasks with different simulated scores. The higher-scoring task gets **16 turns** and the other gets **4**. You can see both the preference and the room left to try the other option.

- **Allocate a test window** — Let two test suites compete for extra runs using a common measure such as newly confirmed failures. Keep compulsory checks on their regular schedule.
- **Test competing routines** — Give two data cleanup methods a score for each validated batch. Use a fixed number of runs to observe which method the scheduler starts to favor.

> [!TIP]
> Run `node examples/demo.cjs` and compare the two counts. The [example runner](examples/demo.cjs) shows how each score is calculated.

You supply the work and the scoring rule. A score that rewards speed alone can favor a fast job that produces poor results.

## Give a new maintenance job its first trial

A fixed list of optional maintenance tasks tends to give the first job the available time. A newly added check can sit at the bottom of the list without ever being tried.

**Worked example** — Give the selector two recurring checks. The existing link checker has ten recorded runs with an average reward of 0.9. A new image-caption audit has no recorded runs. Ask `ucb1Select` for the next task. The untried audit should go first. Record its result using the same scoring rule, then inspect the next selection with both histories present.

**What you gain** — You can verify that an established favorite leaves room to discover a useful new job. Track the measured outcomes to see whether extra runs are worthwhile.

**When to keep it simple** — Use a fixed schedule for mandatory checks. This selector prioritizes optional work and cannot guarantee a deadline.

[Compare related tools](../../../genesis-suite/blob/codex/initial-release/TOOLS.md) · [Test against your current workflow](../../../genesis-suite/blob/codex/initial-release/WORKFLOWS.md)

<details>
<summary><strong>Technical overview</strong></summary>

<p align="center">
  <b>A crash-safe background loop that picks the highest-value task with a bandit, runs it through any runner you plug in, records the outcome, and biases the next pick.</b><br>
  <sub>Autonomous Loop is the daemon that keeps an agent working on its own. Give it a list of tasks and a runner — a shell command, an agent CLI, any async function — and each cycle it selects one task with a UCB1 bandit (balancing proven winners against under-tried options), runs it under a wall-clock timeout, records the outcome and a reward, and updates the task's stats so the next pick is smarter. A pid-liveness lock means only one instance runs and a dead one never wedges the queue. Run one cycle, or loop forever on an interval as a service. Pure Node, zero dependencies, fail-open.</sub>
</p>

</details>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-F0A73C" alt="MIT">
<img src="https://img.shields.io/badge/node-%3E%3D18-F0A73C" alt="node >= 18">
<img src="https://img.shields.io/badge/self--hosted-%240%20to%20run-F0A73C" alt="$0 to run">
</p>

<p align="center">
<code>autonomous-agent</code> · <code>task-runner</code> · <code>ucb1-bandit</code> · <code>daemon</code> · <code>crash-safe</code> · <code>zero-deps</code>
</p>

---

## Why Autonomous Loop

Cron runs the same thing on a timer; an agent loop should choose. Autonomous Loop treats your task list as arms of a bandit: each cycle it picks the task with the best upper-confidence score — exploiting the ones that have paid off, exploring the ones it hasn't tried enough — runs it through a runner you control, and scores the result. Rewards update per-task stats, so over time the loop spends its cycles where they matter. It's crash-safe (a pid-liveness lock, not a timestamp, so a killed process is detected immediately and never blocks the next run), time-bounded (a hard per-cycle timeout kills a hung runner), and honest (every cycle appends an outcome record you can audit). Point the runner at `claude -p`, a test suite, a build, a scraper — anything that returns a result — and let it run.

---

## What it does

| Module | What it does | Signal |
|---|---|---|
| **bandit selector** | UCB1 picks the task with the best exploit/explore score from past rewards | spend cycles where they pay |
| **runner seam** | Runs the chosen task via any injected runner — shell command, agent CLI, async fn | bring your own executor |
| **pid-liveness lock** | One instance at a time; a dead PID is detected and never wedges the queue | crash-safe |

---

## Architecture

```mermaid
flowchart LR
    Q["task list"] --> SEL["UCB1 select\nexploit + explore"]
    SEL --> RUN["runner\n(your executor)"]
    RUN --> REC["record outcome\n+ reward"]
    REC --> STATS[("per-task stats")]
    STATS --> SEL
    LOCK["pid-liveness lock"] -.-> SEL
    classDef acc fill:#4a3410,stroke:#F0A73C,color:#fff;
    class SEL acc;
    class RUN acc;
```

---

## Quickstart

```bash
# 1. no install needed — pure Node builtins
node lib/autonomous-loop.cjs --once            # run one cycle over the example tasks (shell runner)

# 2. loop forever on an interval (run as a service)
node lib/autonomous-loop.cjs --loop --interval=1800

# 3. see the bandit concentrate on the higher-reward task
node examples/demo.cjs

# 4. in your code — bring your own tasks + runner
#   const { runLoop } = require('./lib/autonomous-loop.cjs');
#   await runLoop({ tasks, runner: async (t) => ({ ok: true, output, reward }), once: true });
```

> Task stats + an outcome log persist to ./data (gitignored, auto-created). The default shell runner spawns task.cmd with a hard per-cycle timeout; inject your own runner to drive an agent CLI or any executor. A pid-liveness lock file keeps one loop alive; every stage is fail-open so a bad runner degrades rather than crashing the daemon.

---

## See it run

<p align="center">
  <img src="assets/product.svg" alt="Autonomous Loop — product shot" width="100%">
</p>

---

## Repository layout

```
autonomous-loop/
├── lib/
│   └── autonomous-loop.cjs           ← the loop: UCB1 select → run → record, pid-liveness lock
├── examples/
│   ├── demo.cjs            ← in-process tasks with rewards; watch the bandit concentrate
│   └── tasks.example.json  ← a task list for the shell runner
└── data/                   ← per-task stats + outcome log (gitignored, auto-created)
```

---

## Concepts

| Concept | Meaning |
|---|---|
| **Bandit selector** | UCB1 picks the next task by exploit/explore score computed from past recorded rewards — no scheduler config to hand-tune. |
| **Runner seam** | The loop runs whatever you inject: a shell command, an agent CLI, an async function. The loop is the harness, not the worker. |
| **Reward record** | After each run you record an outcome; the bandit's next pick is biased by it. |
| **Pid-liveness lock** | One instance at a time, enforced by checking the lock-holder PID is actually alive — a crashed run never wedges the queue. |
| **Crash-safe loop** | State persists across restarts; the loop resumes where it died instead of starting over. |

---

## Design principles

1. **Choose, don't just fire.** A bandit spends cycles on the tasks that pay off while still exploring the rest — better than a fixed schedule.
2. **Bring your own executor.** The runner is one function; Autonomous Loop owns the loop, the lock, and the recording, not what a task does.
3. **Crash-safe by construction.** A pid-liveness lock detects a dead process instantly — a killed run never wedges the next one.
4. **Fail-open + auditable.** A throwing runner scores zero and the loop continues; every cycle appends an honest outcome record.

---

<p align="center"><sub>Autonomous Loop · select · run · record · MIT</sub></p>
