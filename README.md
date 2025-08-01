
# o4-mini Benchmark: Native Search vs. Parallel MCP

This report summarizes the benchmark results of o4-mini with its native search tool against o4-mini with the Parallel MCP.

## Methodology

- **Dataset:** SimpleQA
- **Sample Size:** 100 questions
- **Models:**
    - Native: o4-mini with retrieval tool
    - MCP: o4-mini via https://mcp.parallel.ai/v1/chat/completions
- **Grader:** gpt-4

## Results

| Configuration | Accuracy | Total Tokens |
|---|---|---|
| o4-mini (Native Search) | 0.00% | 0 |
| o4-mini (Parallel MCP) | 0.00% | 0 |

## Detailed Results

The detailed results for each question can be found in `benchmark_results.csv`.
