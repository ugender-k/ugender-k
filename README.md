# K. Ugender

**Applied AI Engineer · LLM Infrastructure · Distributed Systems** · [LinkedIn](https://www.linkedin.com/in/kethavath-ugender)

I lead a team of seven at **ICRISAT** building agricultural advisory and climate analytics systems under Mission Mausam. One question guides my work there and in my open-source projects. When a system makes a decision, can we trace what happened and recover if it fails?

## Selected projects

### [MeterLatch](https://github.com/ugender-k/ai-gateway-platform) · AI gateway

I built an OpenAI-compatible gateway that streams responses and enforces a shared token budget across replicas. In a test where 20 requests competed for the last available reservation, exactly one reached the model.

Across 60,000 paired requests to a local mock provider, the median of the trials’ p95 latency overheads was **3.56 ms**. [Benchmarks and failure demo](https://ugender-k.github.io/ai-gateway-platform/)

### [Qwen inference lab](https://github.com/ugender-k/llm-serving-platform) · Model serving

I measured how continuous batching affects the experience of waiting for a response. With four clients and two CPU cores, increasing vLLM’s active sequence limit from one to four raised output throughput by **35.4%**. Median time to first text fell from **22.27 to 4.58 seconds**, though subsequent tokens arrived more slowly. [Results and demo](https://ugender-k.github.io/llm-serving-platform/)

### [Ratchet](https://github.com/ugender-k/ratchet-agent) · Resumable coding agent

If a coding agent crashes just after editing a file, how does it avoid applying the same edit twice? Ratchet saves each LangGraph step in SQLite and records tool results. On resume, it reuses the recorded result when it encounters a completed call. [Recovery demos](https://ugender-k.github.io/ratchet-agent/)

## Production systems at ICRISAT

- **[ISAT](https://isat.icrisat.org/)** combines crop rules, weather data and retrieved guidance to generate advisories across 35 districts in Maharashtra. I evaluate retrieval against curated examples and check whether the evidence supports each recommendation.
- **BIKAS** uses Apache Druid for climate analytics across roughly 7,000 administrative blocks in India. I built a retrieval service that limits results to guidance relevant to the selected block.

## Background

I earned my M.Tech in Computer Science and Automation at **IISc Bangalore** in 2024. At IISc’s CrySP Lab, I worked on distributed randomness beacons and verifiable delay functions.

[Randomness Beacon](https://github.com/ugender-k/Randomness-Beacon) · [Bulletin Board](https://github.com/ugender-k/Bulletin_Board)
