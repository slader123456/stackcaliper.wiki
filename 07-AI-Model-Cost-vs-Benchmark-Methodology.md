# 07. AI Model Cost vs. Benchmark Pareto Methodology

Sorting AI models purely by token price sends production teams onto weak models that break JSON schemas; sorting purely by raw leaderboard rank burns 10x to 40x excess budget per million tokens.

StackCaliper aggregates public pricing and verified evaluation scores (`Aider`, `SWE-bench`, `Chatbot Arena / Elo`, plus official provider rate cards) across frontier models including Claude Opus/Sonnet/Haiku 4.x, OpenAI GPT-5/4.1/o3/o4, Gemini 2.5/3.x, DeepSeek V3/R1, Qwen3, Grok 3/4, Llama 4, Mistral, and Amazon Nova.

## How StackCaliper Computes Your Pareto Recommendation

For any monthly workload (`input_millions` + `output_millions`) and selected `task` (`coding`, `writing`, or `reasoning`):

1. **Monthly Workload Spend** (converted dynamically to `CAD` or your selected currency):
   `Monthly_USD = (input_millions * input_price_usd) + (output_millions * output_price_usd)`
2. **Task Capability Score:** Selected directly from normalized `coding_score`, `writing_score`, or `reasoning_score` (`0..100`).
3. **Pareto Value Score:**
   `Value_Score = Task_Score / (1 + ln(1 + Monthly_USD))`
4. **Savings Comparison vs. Current Baseline Model:**
   Pass `current_sku` (selected alphabetically in the web calculator or passed via `?current_sku=...` in REST/MCP) to compute exact dollar and percentage monthly savings if you route traffic to a higher-value model.

## Example API Request

```bash
curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}"   "https://stackcaliper.ca/api/v1/benchmarks/recommend?task=coding&input_millions=25&output_millions=5&currency=CAD&current_sku=claude-opus-4-6"
```

---
[<- Previous: 06. MCP Server Setup](06-MCP-Server-Setup-Cursor-Claude-Windsurf-VSCode)
<div align="right"><a href="08-CVE-CISA-KEV-and-Runtime-Sunset-Tracking"><strong>Next Page: 08. CVE, CISA KEV &amp; Sunset Tracking -&gt;</strong></a></div>
