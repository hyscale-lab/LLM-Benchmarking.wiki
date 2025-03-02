## LLMetrics Handover Manual

LLMetrics is a continuous benchmarking framework designed to monitor and compare the performance of LLM inference APIs under the vHive serverless ecosystem. This manual provides an overview of how to conduct experiments and understand the workflows.

## Quickstart Guide \-

1. ## Pre-Requisites

Before running LLMetrics, ensure that you have the following:

* **Python 3.8+** installed.  
* **API keys for the required LLM providers** stored in environment variables.  
* **Pip** installed (`pip install --upgrade pip`).

### **Required API Keys across providers**

| Provider | Environment Variable |
| ----- | ----- |
| OpenAI | `OPEN_AI_API` |
| Anthropic | `ANTHROPIC_API` |
| Google Gemini | `GEMINI_API_KEY` |
| TogetherAI | `TOGETHER_AI_API` |
| PerplexityAI | `PERPLEXITY_AI_API` |
| Cloudflare | `CLOUDFLARE_AI_TOKEN` |
| Hyperbolic | `HYPERBOLIC_API` |
| AWS Bedrock | `AWS_BEDROCK_ACCESS_KEY_ID`, `AWS_BEDROCK_SECRET_ACCESS_KEY` |
| Azure | `AZURE_LLAMA_70B_API`, `AZURE_LLAMA_8B_API` |

2. ## Setup

   1. ## **Create a virtual environment** (recommended):       `python -m venv llmetrics-env`       `source llmetrics-env/bin/activate  # Mac/Linux`       `llmetrics-env\Scripts\activate  # Windows`

   2. ## **Install dependencies**:       `pip install -r requirements.txt` 

3. ## Experiment Configuration

## The **experiment configuration file** defines benchmarking parameters. This file is located in `benchmarking/experiments/experiment-config.json`.

### **Example Configuration**

## `{` 	`"providers": ["OpenAI", "Anthropic", "Google"],` 	`"models": ["common-model"],` 	`"num_requests": 100,` 	`"input_tokens": 10,` 	`"streaming": true,` 	`"max_output": 100,` 	`"verbose": true` `}`

### **Config Parameters**

| Parameter | Description |
| ----- | ----- |
| **`providers`** | List of LLM inference providers to benchmark. |
| **`models`** | Models to test (`"common-model"` allows cross-provider comparison). |
| **`num_requests`** | Number of API requests per experiment. |
| **`input_tokens`** | Input prompt length in tokens. |
| **`streaming`** | `true` enables streaming (token-by-token); `false` evaluates full response latency. |
| **`max_output`** | Maximum number of tokens in the response. |
| **`verbose`** | If `true`, enables detailed logging. |

4. ## Running Benchmarks

## To start an experiment, run: `python main.py -c benchmarking/experiments/experiment-config.json`

### **Types of Experiments**

## LLMetrics allows for various benchmarking experiments based on the configuration file:

| Experiment Type | Description | Example Configuration |
| ----- | ----- | ----- |
| **Provider Comparison** | Compare multiple providers to evaluate differences in latency and throughput. | `"providers": ["OpenAI", "Anthropic", "Google", "TogetherAI"]` |
| **Input Length Analysis** | Modify `input_tokens` to assess how different prompt lengths impact response time. | `"input_tokens": [10, 100, 1000]` |
| **Streaming vs. Non-Streaming** | Toggle `streaming` to compare token-by-token generation vs full response retrieval. | `"streaming": true` (for streaming) vs. `"streaming": false` (for non-streaming) |
| **Output Length Impact** | Adjust `max_output` to test how different response sizes affect latency. | `"max_output": [50, 100, 500]` |
| **Model Comparison** | Compare multiple models offered by the same provider. | `"providers": ["Google"], "models": ["Gemini-1.5", "Gemini-1.5-Pro", "Gemini-1.5-Flash"]` |

## By modifying the experiment parameters, users can gain insights into **performance trends, provider optimizations, and workload efficiency**.

5. ## Obtaining Results

### **Generated Benchmark Data**

After the experiment, results are stored in the **benchmark\_graph/ directory**.

| File | Description |
| ----- | ----- |
| `timebetweentokens_<timestamp>.png` | CDF plot of the average **time between tokens**. |
| `timebetweentokens_median_<timestamp>.png` | CDF plot of the **median time between tokens**. |
| `timebetweentokens_p95_<timestamp>.png` | CDF plot of the **95th percentile time between tokens**. |
| `timetofirsttoken_<timestamp>.png` | CDF plot of the **Time-to-First-Token (TTFT)**. |
| `totaltime_<timestamp>.png` | CDF plot of the **end-to-end latency**. |

6. ## Code Structure

LLMetrics is structured into the following key directories:

`LLMetrics/`  
`├── main.py                     # Entry point for running experiments`  
`├── benchmarking/                # Experiment execution logic`  
`│   ├── benchmark_main.py        # Core benchmarking script`  
`│   ├── dynamo_bench.py          # Data storage in DynamoDB`  
`│   ├── experiments/             # Experiment configuration files`  
`├── providers/                   # Individual provider implementations`  
`│   ├── base_provider.py         # Common provider interface`  
`│   ├── new_provider.py          # Example New Provider`  
`├── utils/                       # Utility functions`  
`├── dashboardUI/                 # UI dashboard for results visualization`  
`├── test_files/                   # Unit tests`  
`└── .github/workflows/            # CI/CD automation for continuous benchmarking`

## 7\. Extending LLMetrics: Adding a New Provider

LLMetrics allows you to easily extend benchmarking to additional inference providers.

To add a **new provider**, follow these steps:

### **7.1 Create a New Provider Class**

* Extend `BaseProvider` and implement API logic.  
* Example: **TogetherAI (`together_ai_provider.py`)**.

`from together import Together`  
`from providers.base_provider import BaseProvider`  
`class TogetherAI(BaseProvider):`  
   `def __init__(self):`  
       `"""`  
       `Initializes the TogetherAI provider.`  
       `"""`  
       `together_api = os.environ["TOGETHER_AI_API"]`  
       `super().__init__(api_key=together_api, client_class=Together)`

       `# Define model mappings`  
       `self.model_map = {`  
           `"meta-llama-3.2-3b-instruct": "meta-llama/Llama-3.2-3B-Instruct",`  
           `"common-model": "meta-llama/Llama-3.3-70B-Instruct-Turbo"`  
       `}`

### 7.2 Modify `providers/__init__.py`

To ensure the new provider is registered in the system, add an import:  
	`from .new_provider import NewProvider`

### 7.3 Register the Provider in `get_available_providers()`

Modify `main.py` to include the new provider:

`def get_available_providers():`  
    `available_providers = {`  
        `"NewProvider": NewProvider(),`  
        `"OpenAI": OpenAI(),`  
        `"Anthropic": Anthropic(),`  
        `"Google": GoogleProvider(),`  
    `}`  
    `return available_providers`

## 8\. Workflows: Continuous Weekly Experiments

LLMetrics is designed to run **continuous weekly experiments** from an **AWS VM** to ensure stability and consistent benchmarking conditions.

### Workflow Steps:

1. **Scheduled Execution**: Automated triggers (e.g., **GitHub Actions**) initiate the weekly benchmarking process **every Monday at 8 AM**.  
2. **VM Preparation**: The AWS VM is updated with the latest LLMetrics code and dependencies.  
3. **Experiment Execution**: LLMetrics runs benchmarks across all providers for both **streaming and non-streaming** modes.  
4. **Data Collection**: Performance metrics such as **latency (TTFT, TBT, E2E)** are logged.  
5. **Results Processing**: Data is processed and aggregated for reporting.  
6. **Storage and Visualization**: Results are stored in a **database** and visualized via dashboards to analyze trends over time.

This continuous benchmarking approach allows for tracking LLM API performance over time, identifying trends, and quickly detecting any degradation in service quality across providers.  
By leveraging this framework, researchers and developers can make data-driven decisions about which LLM providers and configurations best suit their specific use cases while staying informed about the evolving landscape of LLM performance.