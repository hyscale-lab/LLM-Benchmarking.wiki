# Maintenance and Development Guide

This page is for maintainers and developers responsible for operating, maintaining, and extending LLMetrics.

This document is intentionally public-facing and tool-agnostic. Keep internal personal tooling notes out of the wiki.

## What This Repository Does

LLMetrics benchmarks LLM inference services across multiple providers and records latency-oriented metrics such as:

- Time to first token
- Time between tokens
- End-to-end response time
- Tokens per second
- Vision encoder TTFT for VQA
- Accuracy for reasoning models when a dataset is configured

The repository also contains:

- A dashboard frontend in `dashboardUI/`
- An AWS Lambda backend in `function/`
- GitHub Actions workflows for benchmark runs, CI, and deployment

## High-Level Architecture

### Benchmark runner

- Entry point: [main.py](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/main.py)
- `main.py` loads `.env`, parses CLI args, validates config, and dispatches to the benchmark runner
- `benchmarking/benchmark_main.py` is the default local benchmark orchestrator
- `benchmarking/dynamo_bench.py` is used when `"backend": true` in config, and persists benchmark results to DynamoDB

### Providers

- Provider implementations live in `providers/`
- `providers/provider_interface.py` defines the common interface and shared benchmark flows
- `providers/base_provider.py` is used for OpenAI-compatible providers
- Native SDK providers such as Anthropic, AWS Bedrock, Google, and Azure implement the interface directly
- Each provider owns a `model_map` that maps canonical aliases to provider-specific model IDs

Canonical aliases used across the project:

- `common-model`
- `cache-model`
- `reasoning-model`
- `vision-model-01`
- `vision-model-02`

### Supported input types

Configured via `input_type` in benchmark JSON:

- `static`: repeated fixed prompt
- `trace`: replays trace-derived requests through the proxy/load generator
- `multiturn`: conversational benchmark, including prompt caching logic for supported providers
- `vqa`: two-pass vision benchmark to isolate vision encoder TTFT

### Dashboard and API

- Frontend: `dashboardUI/`
- API backend: [function/function.py](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/function/function.py)
- Lambda function name in deploy workflow: `llmetricsLambda`
- Data source: DynamoDB table `BenchmarkMetrics`

API routes currently exposed by the Lambda:

- `GET /default/metrics/period`
- `GET /default/metrics/date`
- `GET /default/metrics/vllm`

## Day-to-Day Maintenance Responsibilities

Maintainers will usually be doing one of these:

- Updating provider model mappings when vendors deprecate or rename models
- Running benchmark experiments manually or through GitHub Actions
- Maintaining deployment secrets for AWS and the dashboard
- Reviewing benchmark result quality and data continuity in DynamoDB
- Fixing dashboard/API regressions when data shape changes
- Keeping benchmark configs aligned with current providers and models

## Local Development Rules

These are especially important local workflow rules for this repository:

- Use `/Users/tttennnnn/miniconda3/envs/llmetrics/bin/python` for Python commands
- Do not use bare `python`
- Benchmark entry command:
  `/Users/tttennnnn/miniconda3/envs/llmetrics/bin/python main.py -c config.json`
- Use `/Users/tttennnnn/miniconda3/envs/llmetrics/bin/pip install -r requirements.txt` for dependencies
- Do not commit one-off scripts

## Benchmark Config and Execution

Typical benchmark config fields:

- `providers`
- `models`
- `input_type`
- `num_requests`
- `input_tokens`
- `max_output`
- `streaming`
- `verbose`
- `backend`
- `dataset`
- `caching`

Useful commands:

```bash
/Users/tttennnnn/miniconda3/envs/llmetrics/bin/python main.py --list
/Users/tttennnnn/miniconda3/envs/llmetrics/bin/python main.py -c config.json
```

Important validation behavior in [main.py](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/main.py):

- `static` input requires `input_tokens` to be one of `10, 100, 1000, 10000, 100000`
- `max_output` must be between `100` and `5000`
- If `dataset` is set, the file must exist
- If `vLLM` is selected, `--vllm_ip` is required

## Datasets and Environment Variables

Non-static benchmarks depend on local dataset paths provided by environment variables:

- `TRACE_DATASET_PATH`
- `MULTITURN_DATASET_PATH`
- `VQA_DATASET_PATH`

Other important environment variables and secrets:

- Provider API keys
- `HF_TOKEN` for VQA tokenizer downloads
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `REACT_APP_API_URL`

If a run unexpectedly fails, the first thing to check is whether the environment variables still point to valid credentials, regions, and local dataset paths.

## Prompt Caching Notes

Prompt caching behavior is provider-specific and worth preserving carefully during maintenance:

- Anthropic and AWS Bedrock use explicit cache markers
- Google creates an explicit cache resource before inference
- Azure and OpenAI rely on automatic prefix caching
- Groq benefits from hardware-level KV caching but does not expose standard cache accounting
- Cloudflare, Hyperbolic, PerplexityAI, and TogetherAI currently have no caching support in this repo

There are also branch-specific differences in multiturn behavior, especially around the `ttft-analysis` branch versus `main`. If a future admin is comparing old CSV logs or papers against current code, this difference matters.

## GitHub Actions and Deployment

Current workflows in `.github/workflows/` include:

- `baseline_single_model.yml`
- `baseline_multiple_models.yml`
- `compare_providers.yml`
- `compare_providers_streaming.yml`
- `deploy_dashboard.yml`
- `deploy_function.yml`
- `linters.yml`
- `test_dashboard_build.yml`
- `ttft_analysis_trace_multiturn.yml`
- `unit_test.yml`

Deployment behavior to know:

- [deploy_function.yml](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/.github/workflows/deploy_function.yml) deploys Lambda code on pushes to `main` when `function/**` or workflow files change
- [deploy_dashboard.yml](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/.github/workflows/deploy_dashboard.yml) deploys the React dashboard on every push to `main`

This means a push to `main` can have production effects. Treat `main` as a deployment branch, not just a collaboration branch.

## Maintainer Access Checklist

Anyone taking responsibility for maintenance or development should have:

- Access to repository settings and Actions
- Access to required GitHub secrets
- AWS access for Lambda and DynamoDB
- Access to provider API credentials or the credential management process
- Access to the benchmark datasets or instructions for obtaining them
- Context on which workflows are still actively used versus historical
- Awareness of the repository's local development conventions and command paths

## Common Maintenance Tasks

### Add or update a provider model

1. Update the provider's `model_map` in `providers/`
2. Verify the provider still supports the benchmarked features used in this repo
3. Run `main.py --list` to confirm the mapping is exposed correctly
4. Test with a small local config before changing experiment configs or workflows

### Adjust dashboard/API behavior

1. Update the Lambda response shape in `function/function.py` if needed
2. Update dashboard API usage in `dashboardUI/src/services/api.js`
3. Verify pages consuming that data still render correctly
4. Be careful when changing metric field names because historical DynamoDB data may still use the old schema

### Run a manual benchmark safely

1. Start from an existing config in `benchmarking/experiments/`
2. Reduce scope first, such as one provider and one model
3. Confirm the required dataset path or API key exists before running
4. Enable `"backend": true` only if the run should persist to DynamoDB

## Risks and Footguns

- Provider APIs change often; model IDs and SDK assumptions can drift
- The dashboard deploys on every push to `main`
- The Lambda deploy also triggers from workflow changes, not only function code changes
- Multiturn results can be misinterpreted if you do not account for branch-specific behavior
- Secrets and dataset paths are external to the repo, so failures are often environmental rather than code bugs

## Suggested Wiki Structure

If you want to expand the wiki beyond a single page, a good structure is:

- `Maintenance and Development Guide`
- `Running Benchmarks`
- `Provider Maintenance`
- `Dashboard and Lambda Deployment`
- `Datasets and Secrets`
- `Known Branch Differences`

## Maintainer Notes

If you update this page later, keep it aligned with the repository's actual development workflow, deployment setup, and operational conventions.
