# Quickstart

## Auth And Setup

```bash
gpc --version
gpc auth init --service-account /path/to/service-account.json
gpc setup --auto --project-id play-prod --package-name com.example.app --dir ./play
gpc auth status
```

## Bootstrap Local State

```bash
gpc bootstrap --package-name com.example.app --dir ./play --write-project-config
gpc diff listing --package-name com.example.app --dir ./play/listing
```

## Release Flow

```bash
gpc release verify --package-name com.example.app --aab ./app.aab --notes-text "Bug fixes"
gpc release full --package-name com.example.app --manifest ./release.yaml --dry-run
gpc release full --package-name com.example.app --manifest ./release.yaml --confirm
gpc bundles wait --package-name com.example.app --version-code 123456
```

## Reporting And Notifications

```bash
gpc reports summary --package-name com.example.app
gpc reports financial list --bucket play_financial_reports --prefix earnings/
gpc notify webhook --url https://hooks.example.com/deploy --event release.completed --input ./summary.json
```

## Workflow Engine

```bash
gpc workflow run --file .gpc/workflow.yml --dry-run
gpc workflow run --file .gpc/workflow.yml --confirm
```

## Useful Defaults

- `GPC_DEFAULT_OUTPUT=json` for CI
- `.gpc.yaml` for package, profile, output, and track defaults
- `gpc doctor --package-name com.example.app` for environment diagnostics
