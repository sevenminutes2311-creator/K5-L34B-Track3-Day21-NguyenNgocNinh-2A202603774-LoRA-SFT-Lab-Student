# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.15 | 1.00 | 947 | 8871 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1918 | 9895 | live |
| base-sql-few | sql | few | 0.28 | 0.20 | 0.62 | 471 | 1778 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.95 | 1.00 | 1034 | 3039 | live |
| adapted-sql-few | sql | few | 0.47 | 0.40 | 1.00 | 471 | 1094 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 9895,
  "adapted": 3039
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.4,
  "delta": 0.2
 }
}
```
