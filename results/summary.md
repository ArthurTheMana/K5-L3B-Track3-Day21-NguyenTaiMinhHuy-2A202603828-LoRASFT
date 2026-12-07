# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.15 | 1.00 | 947 | 8950 | live |
| base-tool-few | tool | few | 0.40 | 0.35 | 1.00 | 1918 | 10060 | live |
| base-sql-few | sql | few | 0.30 | 0.20 | 0.75 | 471 | 1683 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1038 | 3053 | live |
| adapted-sql-few | sql | few | 0.42 | 0.35 | 0.95 | 471 | 1222 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 10060,
  "adapted": 3053
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.35,
  "delta": 0.15
 }
}
```
