# Contributing to Efficiency Autoresearch

[Open an issue](https://github.com/ijdf/efficiency-autoresearch/issues/new) or join an existing replication. A public handle is enough for project credit.

## Propose a target

Name the upstream project and a common workload. Explain what work might be redundant, how to show the path runs, and what result would disprove the idea. Include an input others can obtain legally and a way to compare the original and modified outputs. See [the experiment guide](PROGRAM.md) before running a search.

## Share a replication

The most useful contribution is a clean rerun. Share your chosen public identifier, machine, OS, compiler, tool versions, exact git revision, source and input hashes, complete paired results, failures and deviations. Review logs for local paths and secrets first. Keep each contributor's role distinct. For AI assistance record provider, exact model and snapshot, effort if exposed, agent version and role. Mark unavailable fields unknown. Never infer model identity from performance.

For a new experiment, record the hypothesis, immutable baseline, allowed changes, budgets, primary tests and rejection rule before timing. Keep exploratory tests separate. Preserve failed attempts. Never change the evaluator as part of a candidate patch. A change to encoded bytes belongs in a separate quality and bitrate study with independent holdouts.

Only submit code you can distribute under GPL-2.0-or-later. Keep upstream notices. Send source diffs and data, no binaries, confidential material or third-party media. Review proposed patches in isolation. The runner builds native code and its resource limits provide no security boundary. Never run an untrusted checkout with credentials or access to personal data.
