# 07. AI Model Cost vs. Benchmark Pareto Methodology

StackCaliper combines public provider rate cards with verified coding, writing, and reasoning evaluations (Aider, SWE-bench, Chatbot Arena / Elo) so engineering teams maximize capability per dollar instead of sorting blindly by raw token rate.

## How StackCaliper Computes Your Pareto Recommendation

1. **Monthly Workload Spend: **`Monthly_USD = (input_millions * input_price_usd) + (output_millions * output_price_usd)` converted live into CAD or your chosen display currency.
2. **Task Capability Score: **Normalized 0-100 score from coding_score, writing_score, or reasoning_score.
3. **Pareto Value Score: **`Value_Score = Task_Score / (1 + ln(1 + Monthly_USD))`
4. **Savings Comparison vs. Current Baseline: **Pass current_sku to compute exact monthly currency savings and percentage delta.

---
[<- Previous: 06. MCP Setup (Editors)](06-MCP-Server-Setup-Cursor-Claude-Windsurf-VSCode)
<div align="right"><a href="08-CVE-CISA-KEV-and-Runtime-Sunset-Tracking"><strong>Next Page: 08. CVE, KEV &amp; EOL Tracking -&gt;</strong></a></div>
