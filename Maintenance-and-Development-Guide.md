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
python main.py --list
python main.py -c config.json
```

Important validation behavior in [main.py](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/main.py):

- `static` input requires `input_tokens` to be one of `10, 100, 1000, 10000, 100000`
- `max_output` must be between `100` and `5000`
- If `dataset` is set, the file must exist
- If `vLLM` is selected, `--vllm_ip` is required

## Datasets and Environment Variables

For local runs, non-static benchmarks depend on dataset paths provided by environment variables:

- `TRACE_DATASET_PATH`
- `MULTITURN_DATASET_PATH`
- `VQA_DATASET_PATH`

When running benchmarks locally, also set the provider credentials and other required environment variables described in [README.md](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/README.md) before starting the run.

In GitHub Actions, these paths are set by the benchmark workflow itself rather than by a committed config file. In `.github/workflows/compare_providers_streaming.yml`, the pipeline downloads datasets from GitHub Releases and exports the corresponding environment variables through `$GITHUB_ENV`:

- Trace runs download `trace_conv.json` and set `TRACE_DATASET_PATH`
- Cache-aware multiturn runs download `multiturn.json` and set `MULTITURN_DATASET_PATH`
- No-cache multiturn runs download `multiturn_no_cache.json` and set `MULTITURN_DATASET_PATH`
- VQA runs download `vqa_dataset.tar.gz`, extract `vqa.jsonl` and `val2014/`, then set `VQA_DATASET_PATH`

Other important environment variables and secrets:

- Provider API keys
- `HF_TOKEN` for VQA tokenizer downloads
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `REACT_APP_API_URL` for deploying dashboard

If a run unexpectedly fails, the first thing to check is whether the environment variables still point to valid credentials, regions, and dataset paths. For GitHub Actions failures, also verify that the expected release assets still exist and match the filenames used in the workflow.

## Prompt Caching Notes

Prompt caching behavior is provider-specific and worth preserving carefully during maintenance:

- Anthropic and AWS Bedrock use explicit cache markers
- Google creates an explicit cache resource before inference
- The rest requires no code changes to leverage prompt caching (either no support or automatic caching)
  - Based on latest findings, Azure, OpenAI, and Groq rely on automatic caching
  - Groq's API usage data does not expose cache read/write accounting
  - Cloudflare, Hyperbolic, PerplexityAI, and TogetherAI do not have prompt caching support

There are also branch-specific differences in multiturn behavior, especially around the `ttft-analysis` branch versus `main`. If a future admin is comparing old CSV logs or papers against current code, this difference matters.

## GitHub Actions and Deployment

Current workflows in `.github/workflows/` include:

- `baseline_single_model.yml` (inactive/stale)
- `baseline_multiple_models.yml` (inactive/stale)
- `compare_providers.yml` (inactive/stale)
- `compare_providers_streaming.yml`
- `deploy_dashboard.yml`
- `deploy_function.yml`
- `linters.yml`
- `test_dashboard_build.yml`
- `ttft_analysis_trace_multiturn.yml`
- `unit_test.yml`

Deployment behavior to know:

- `compare_providers_streaming.yml` is the workflow responsible for the weekly benchmark runs
- That workflow also prepares benchmark datasets by downloading release assets and exporting dataset paths at runtime
- [deploy_function.yml](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/.github/workflows/deploy_function.yml) deploys Lambda code on pushes to `main` when `function/**` or workflow files change
- [deploy_dashboard.yml](/Users/tttennnnn/Desktop/NTU/FYP/LLM-Benchmarking/.github/workflows/deploy_dashboard.yml) deploys the React dashboard on every push to `main`