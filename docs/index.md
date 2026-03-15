# gpc

`gpc` is a fast, scriptable Google Play Console CLI for publishing, reporting, rollout safety, monetization, and CI automation.

## Why It Exists

Google Play Console workflows are often spread across manual console steps, custom scripts, and fragmented CI jobs. `gpc` brings those flows into a single CLI with explicit flags, automation-safe JSON output, and wide API coverage.

## What You Can Do

- bootstrap a local store workspace with `gpc bootstrap`
- validate and ship releases with `gpc release verify`, `gpc release full`, and `gpc bundles wait`
- gate rollouts with Play vitals thresholds
- manage listings, subscriptions, products, and internal sharing
- query Play Developer Reporting and financial report exports
- run declarative `.gpc/workflow.yml` pipelines

## Docs In This Site

- [Install](install.md): setup options for local use and CI
- [Quickstart](quickstart.md): common commands and first workflows
- [Command Reference](command-reference.md): imported command snapshot from the main repo
- [Comparison](comparison.md): high-level positioning and current differentiators

## Source Of Truth

The CLI code lives in the main repo:

- [leszko11/google-play-console-cli](https://github.com/leszko11/google-play-console-cli)

For authoritative command behavior, prefer `gpc --help` and `gpc <command> --help`.
