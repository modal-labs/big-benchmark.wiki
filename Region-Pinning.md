Stopwatch pins all benchmarks to specific regions in order to improve the reliability of its results.
When writing a config, this may be defined with the `region` key, as it is in the config below:

```yaml
id: llama3
base_config:
  model: meta-llama/Llama-3.1-8B-Instruct
  region: us-east-1
  llm_server_type: vllm
  data: prompt_tokens=1024,output_tokens=128
  gpu: H100
```

This will pin both the client (making requests) and the server (running vLLM) to `us-east-1`.
If you wish to pin the client and server to separate regions, you may do so as follows:

```yaml
id: llama3
base_config:
  model: meta-llama/Llama-3.1-8B-Instruct
  client_region: us-east-1
  server_region: us-chicago-1
  llm_server_type: vllm
  data: prompt_tokens=1024,output_tokens=128
  gpu: H100
```

## Recommended defaults

When writing your own configs, we recommend pinning your benchmarks to the following regions to take advantage of Modal's increased availability and to run your benchmarks more quickly:

| GPU Type |     Region     |
| :------: | :------------: |
|   A10    | `us-ashburn-1` |
|   B200   | `us-ashburn-1` |
|   H100   | `us-chicago-1` |
|   H200   |   `us-east2`   |
|   L40S   | `us-ashburn-1` |