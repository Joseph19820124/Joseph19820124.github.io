---
title: AWS Bedrock Usage Report
---

# AWS Bedrock Usage Report

**Region:** eu-west-2
**Profile:** uk-2
**Report Date:** 2026-02-05
**Period:** Last 30 days

---

## Usage Summary

| Model | Invocations | Input Tokens | Output Tokens |
|-------|-------------|--------------|---------------|
| Claude Opus 4.5 | 705 | 2,394 | 158,828 |
| Claude Haiku 4.5 | 69 | 54,639 | 1,206 |
| **Total** | **774** | **57,033** | **160,034** |

---

## Daily Breakdown

### Claude Opus 4.5

| Date | Invocations | Input Tokens | Output Tokens |
|------|-------------|--------------|---------------|
| 2026-02-02 | 262 | 773 | 44,510 |
| 2026-02-03 | 328 | 868 | 76,942 |
| 2026-02-04 | 115 | 753 | 37,376 |

### Claude Haiku 4.5

| Date | Invocations | Input Tokens | Output Tokens |
|------|-------------|--------------|---------------|
| 2026-02-04 | 69 | 54,639 | 1,206 |

---

## Cost Estimation

### Pricing Reference (eu-west-2, per 1M tokens)

| Model | Input Price | Output Price |
|-------|-------------|--------------|
| Claude Opus 4.5 | $15.00 | $75.00 |
| Claude Haiku 4.5 | $0.80 | $4.00 |

### Calculated Costs

**Claude Opus 4.5:**
- Input: 2,394 tokens / 1M × $15 = **$0.036**
- Output: 158,828 tokens / 1M × $75 = **$11.91**
- Subtotal: **$11.95**

**Claude Haiku 4.5:**
- Input: 54,639 tokens / 1M × $0.80 = **$0.044**
- Output: 1,206 tokens / 1M × $4 = **$0.005**
- Subtotal: **$0.05**

---

## Total Estimated Cost: **$12.00**

---

## Notes

- Estimates based on standard on-demand pricing
- AWS Cost Explorer may have 24-48 hour delay
- Cache tokens (if applicable) may have discounted rates
- Actual billing may vary due to discounts or free tier usage

---

[Back to Dashboard](./index.html)
