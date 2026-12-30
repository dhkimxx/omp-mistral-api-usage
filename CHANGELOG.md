# Changelog

## 1.0.0

First standalone release of `omp-mistral-api-usage`.

- Show the built-in `mistral` provider's API allowance in `omp usage`, `/usage` and the status bar.
- Report monthly usage, reset time and pay-as-you-go policy when available. Use percentages when the billing service does not supply a USD amount.
- Use omp's existing API credential. No additional login, models, inference requests or fallback rules.
