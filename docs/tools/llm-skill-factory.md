# LLM Skill Factory

## Overview

LLM Skill Factory is a local studio (Streamlit UI + CLI) for authoring, validating and versioning `SKILL.md` files, with an eval harness that measures whether a skill actually changes model results. `python -m skill_factory eval <slug>` runs a held-out prompt set against the base model and against base + skill, and reports the lift with a bootstrap 95% confidence interval, so a skill that makes results worse is visible instead of assumed to help.

It works on the skill layer of an agent stack, not on the agent runtime: it does not trace production runs and does not watch a live agent.

## Key Features

- **Base vs. base + skill comparison**: the same held-out prompts run with and without the skill, and the difference is reported
- **Bootstrap 95% confidence interval**: the lift is an interval, not a bare delta
- **Multi-provider**: OpenRouter, MiniMax, Kimi/Moonshot, or any OpenAI-compatible endpoint
- **Filesystem-first library**: every skill is plain `SKILL.md` + `metadata.json`, versioned as `skills/<slug>/v<n>/`
- **Offline proof path**: `make demo` runs the whole pipeline on scripted data with no API key and no network
- **Multi-stage generation**: spec → outline → draft → refine → validate → save, with approval gates

## Limitations

- No skill in the repository has a published measured lift yet; every number in the docs and demos is labelled synthetic or illustrative.
- Real evals need a provider API key. Only `make demo` runs offline, and it runs on synthetic data.
- Not on PyPI; install from a clone with `pip install -e ".[dev]"`.
- It evaluates skills on a prompt set you supply; it does not detect failures inside a live agent run.

## Pricing

- **Open source**: MIT, free
- **Self-hosted**: runs locally; the only cost is whatever your model provider charges for the eval runs

## Additional Resources

- **Documentation**: [README](https://github.com/Mine-FNL/LLM-Skill-Factory-Tool#readme)
- **GitHub Repository**: [https://github.com/Mine-FNL/LLM-Skill-Factory-Tool](https://github.com/Mine-FNL/LLM-Skill-Factory-Tool)
- **Offline demo**: `make demo` after `pip install -e ".[dev]"`
