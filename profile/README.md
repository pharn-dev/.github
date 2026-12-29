# Pharn

**Agents write the code. You still ship it.**

Open-source tools for developers who work with coding agents.

No SaaS. No signup. Just tools.

## Tools

### [pharn-guard](https://github.com/pharn-dev/pharn-guard) — A merge gate with no LLM in it

A coding agent can get CI back to green by fixing a bug.
It can also get there by skipping the test that caught it.

Pharn Guard checks pull requests for uncovered code, deleted or
weakened tests, risky dependencies and secrets in agent configurations.

One GitHub Action. One PR comment. One status check.
Same input, same verdict, every time.

### [pharn-loop](https://github.com/pharn-dev/pharn-loop) — From a task to a branch ready for review

Give a coding agent a task. Pharn Loop drives it through implementation,
testing and verification until the checks pass or a limit is reached.

Works with Claude Code, Codex CLI and other headless coding agents.
Uses Pharn Guard to verify the result.

*Early development.*

### [pharn-node-diagnostics](https://github.com/pharn-dev/pharn-node-diagnostics) — See what your Node.js app is doing

Lightweight runtime diagnostics for Node.js.

Event loop lag, memory usage, garbage collection, HTTP request traces
and stream backpressure. A local dashboard for you and structured
output for your coding agent.

## Contributing

Found a bug? Have an idea? Want to contribute?

Open an issue or send a pull request in the relevant repository.
