# omp-mistral-api-usage

Show the monthly API allowance for [omp](https://github.com/can1357/oh-my-pi)'s built-in `mistral` provider. The monitor uses the credential omp already resolves for that provider. It does not store keys, register models, send inference requests or configure fallback rules.

## Install

```sh
omp plugin install github:dhkimxx/omp-mistral-api-usage
omp usage --provider mistral
```

Restart running omp sessions. Configure the built-in Mistral API credential in omp if you haven't already. No Vibe installation or Vibe login is needed.

Open `/usage` or run `omp usage --provider mistral --json` to check the API budget without switching models. The status bar shows the API budget while a `mistral/*` model is active. Monitoring is read-only; it does not prevent you or an existing routing rule from sending API requests.

## Replacing the marketplace installation

If you installed the monitor from `mistral-tools`, remove that copy before installing from GitHub:

```sh
omp plugin uninstall omp-mistral-api-usage@mistral-tools
omp plugin marketplace remove mistral-tools
omp plugin install github:dhkimxx/omp-mistral-api-usage
```

Leave your model configuration, provider login and any separate [Vibe plugin](https://github.com/dhkimxx/omp-mistral-vibe) unchanged. To remove the direct installation later, run `omp plugin uninstall omp-mistral-api-usage`.

## Reading the report

- The monitor reads only the API allowance from Mistral's billing response. Vibe subscription usage is not included.
- When billing supplies a positive monthly USD budget, the dollar amount used is calculated from the reported percentage. Otherwise the monitor reports percentages, not estimated dollar amounts. An excluded allowance produces no report; a legacy zero budget is shown as unknown.
- Reset time, plan and pay-as-you-go status are shown when available. A plan with overage enabled may still accrue charges beyond 100%.
- Only `https://api.mistral.ai/v1/billing/budget` and `/v1/billing/subscription` on that origin are queried. Redirects and custom API origins are not followed. If the report is missing, check your API credential and billing permissions (`see_org_inference_usage`).

## Development

Run `npm ci && npm run verify` for type checking and Bun tests. To use a checkout instead of the GitHub installation, run `omp plugin link .`.
