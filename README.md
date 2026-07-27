<!-- Repo slug: awesome-agent-testing (kept for search/discovery) -->

<p align="center">
  <img src="banner.svg" alt="Agent Smith's Test Suite" width="100%">
</p>

# Agent Smith's Test Suite [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> *"Never send a human to do a machine's job."*
>
> A curated list of tools, frameworks, benchmarks, and resources for **testing and evaluating AI agents** — because the only thing scarier than one broken agent is a thousand copies of it shipping to prod.

Agents don't just return an answer — they produce a *trajectory*: a chain of reasoning, tool calls, and intermediate steps that unfolds over many turns. A one-word prompt change can silently regress the whole thing, and traditional tests won't catch it. Mr. Smith would like a word. This list collects the ecosystem that keeps your agents in line.

If this saved you time, a ⭐ is the red pill. Contributions welcome — see [Contributing](#contributing).

## Contents

- [Evaluation Frameworks & Harnesses](#evaluation-frameworks--harnesses)
- [Trajectory & Tool-Call Evaluation](#trajectory--tool-call-evaluation)
- [Benchmarks & Datasets](#benchmarks--datasets)
- [Leaderboards](#leaderboards)
- [Safety, Red-Teaming & Robustness](#safety-red-teaming--robustness)
- [Observability & Tracing for Evals](#observability--tracing-for-evals)
- [Metrics & Methodology](#metrics--methodology)
- [Articles & Guides](#articles--guides)
- [Papers & Surveys](#papers--surveys)
- [Contributing](#contributing)

## Evaluation Frameworks & Harnesses

General-purpose frameworks for writing and running evals against agents and LLM apps.

- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-native evaluation framework with G-Eval, DAG metrics, and a full agentic eval harness. Apache-2.0.
- [OpenAI Evals](https://github.com/openai/evals) - Registry-based framework for reproducible, benchmark-style evals. MIT.
- [MLflow Evaluation](https://github.com/mlflow/mlflow) - Evaluates full execution traces including tool calls, reasoning chains, and planning decisions, inside the widely deployed MLflow platform.
- [Promptfoo](https://github.com/promptfoo/promptfoo) - Declarative test cases for prompts and agents from a simple config, with a strong red-team module (see below).
- [RAGAS](https://github.com/explodinggradients/ragas) - Lightweight toolkit built specifically for evaluating RAG pipelines (faithfulness, context relevance, answer correctness).
- [Giskard](https://github.com/Giskard-AI/giskard) - Testing framework that scans LLM apps for correctness, bias, and robustness issues.
- [TruLens](https://github.com/truera/trulens) - Instrumentation and feedback functions for evaluating and tracking LLM app quality.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework for large-scale LLM evaluations from the UK AI Safety Institute.

## Trajectory & Tool-Call Evaluation

Agent-specific evaluators that score the *path*, not just the final answer.

- [agentevals](https://github.com/langchain-ai/agentevals) - Ready-made evaluators focused squarely on agent trajectories (Python & TypeScript). MIT.
- [Berkeley Function-Calling Leaderboard (BFCL)](https://github.com/ShishirPatil/gorilla) - The de facto standard for function-calling, using AST-based evaluation across single-turn, parallel, multi-turn, and agentic scenarios.
- [τ²-bench / tau2-bench](https://github.com/sierra-research/tau2-bench) - Benchmark for tool-agent-user interaction in realistic, multi-turn conversational tasks (the maintained successor to the original τ-bench).

## Benchmarks & Datasets

Standardized tasks to measure agent capability, planning, and tool use.

- [ToolBench](https://github.com/OpenBMB/ToolBench) - Large-scale tool-use and function-calling across thousands of real APIs.
- [AppWorld](https://appworld.dev) - Controllable world of apps and people for benchmarking interactive coding agents.
- [WebArena](https://github.com/web-arena-x/webarena) - Realistic, self-hostable web environment for evaluating web-navigation agents.
- [AssistantBench](https://assistantbench.github.io) - Realistic, time-consuming web tasks that test open-ended agent behavior.
- [GAIA](https://huggingface.co/datasets/gaia-benchmark/GAIA) - General AI assistant benchmark of real-world questions requiring reasoning, tool use, and multimodality.
- [ClawBench](https://github.com/reacher-z/ClawBench) - Browser-agent benchmark covering 153 everyday tasks across 144 live websites, with request-level outcome evaluation and multi-layer execution traces.
- [AgentBench](https://github.com/THUDM/AgentBench) - Multi-environment benchmark evaluating LLMs as agents across 8 distinct settings.
- [SWE-bench](https://github.com/princeton-nlp/SWE-bench) - Real GitHub issues for evaluating coding agents end-to-end.

## Leaderboards

- [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html) - Standardized tool-calling evaluation and rankings.
- [Agent Leaderboard (Hugging Face)](https://huggingface.co/blog/pratikbhavsar/agent-leaderboard) - Evaluates AI agents across multi-domain scenarios.

## Safety, Red-Teaming & Robustness

Adversarial testing: prompt injection, jailbreaks, tool misuse, and harmful behavior.

- [Promptfoo Red-Team](https://github.com/promptfoo/promptfoo) - Scans for 50+ vulnerability types including prompt injection, jailbreaks, PII leaks, and tool misuse.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - Dynamic environment for evaluating agent resilience against prompt-injection attacks.
- [garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner probing for a wide range of failure and attack modes.
- [AgentHarm](https://huggingface.co/datasets/ai-safety-institute/AgentHarm) - Benchmark for measuring the harmfulness of LLM agent behavior.

## Observability & Tracing for Evals

Trace capture that feeds evaluation — you can't score what you can't see.

- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform with tracing plus cost/eval attribution at the span level.
- [Phoenix](https://github.com/Arize-ai/phoenix) - Open-source observability with sandboxed code evaluators and LLM-jury scoring.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry-based instrumentation for LLM apps and agent frameworks.

## Metrics & Methodology

Approaches for deciding whether an agent run was actually good.

- **LLM-as-a-judge** - Using a strong model to score outputs against a rubric; the backbone of most modern qualitative evals.
- **G-Eval** - Chain-of-thought, criteria-driven scoring for nuanced qualitative metrics.
- **Trajectory match** - Comparing the agent's sequence of tool calls/steps against an expected path (exact, in-order, or set-based).
- **Task completion / success rate** - Did the agent achieve the goal, measured by programmatic assertions on final state.
- **Tool-call correctness** - AST- or schema-based checks that the right tool was called with the right arguments.

## Articles & Guides

- [AI Agent Eval Frameworks 2026: Testing Guide & Tools](https://www.digitalapplied.com/blog/ai-agent-eval-frameworks-testing-guide-2026)
- [LLM Agent Evaluation Metrics in 2026: Tool Calling, Task Completion, Reasoning & Trace-Based Evals](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide)
- [10 AI Agent Benchmarks](https://www.evidentlyai.com/blog/ai-agent-benchmarks)
- [Top 5 Agent Evaluation Frameworks (MLflow)](https://mlflow.org/top-5-agent-evaluation-frameworks/)

## Papers & Surveys

- [Evaluation and Benchmarking of LLM Agents: A Survey](https://arxiv.org/abs/2507.21504) - Broad survey of datasets, benchmarks, and methods for evaluating LLM agents.

## Contributing

Contributions are very welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. In short: one item per pull request, keep the description to a single objective sentence, and make sure the entry is genuinely useful and actively maintained.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related rights to this work.
