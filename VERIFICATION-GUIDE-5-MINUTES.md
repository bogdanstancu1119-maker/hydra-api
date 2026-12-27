# Hydra-PSIE: a five-minute guide to exploring and verifying

A deterministic, auditable platform. You need no API keys, no approvals and no long documentation to see for yourself how it works. Four steps, about five minutes; each step says what to look for in the result, so a proof can be told apart from a promise.

## Step 1 — Call the open API (1 minute, no account, no key)

```bash
curl -s -X POST https://hidra-smart-core.base44.app/functions/hydraApiLiber \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"What is the state of the system?"}'
```

What to look for:

- `motor: "intern_determinist"` and `apeluri_llm_externe: 0` — the answer does not come from an external language model.
- `structura`, `segmente`, `urmator` — the answer is served in slices, each with its index and the fingerprint of the whole: a transport cut is visible, not guessed.
- anything not measured is declared missing, never zero.
- the prompt limit is **2000 characters**; above it, `400` with `code: "prompt_too_long"`.

## Step 2 — Run the automated contract check (1 minute, no dependencies, Node 18+)

```bash
curl -O https://hidra-smart-core.com/api-repo/verify.mjs
node verify.mjs
```

or, from the repository:

```bash
git clone https://github.com/bogdanstancu1119-maker/hydra-api
cd hydra-api && node verify.mjs
```

What to look for:

- `9/9 checks passed — production matches contract v1` (measured 27 December 2026).
- `400 prompt_too_long` above 2000 characters, `400 prompt_missing` with no prompt, `405` for a method outside the contract.
- `409 quarantine` for a hostile request: stopped before the engine, its signature kept, and it never reaches a model.

## Step 3 — Read the panels and registries (2 minutes, no account for the public part)

- Governance: https://hidra-smart-core.com/guvernare
- Capacity, measured on your device: https://hidra-smart-core.com/capacitate
- Observation: https://hidra-smart-core.com/observare
- Indicators: https://hidra-smart-core.com/indicatori
- Fractalisation: https://hidra-smart-core.com/fractalizare
- Collaboration: https://hidra-smart-core.com/colaborare
- API and browser tester: https://hidra-smart-core.com/api

What to look for: every figure carries its formula, source and reading time; fields declared unmeasured stay unmeasured with the reason written beside them; internal modules require a simple account, the public part does not.

## Step 4 — Leave a measurable trace (1 minute)

The platform rule is the double reading: a figure is believed once it has been read twice, on different dates.

1. Write down what you tested, the figure you obtained (latency, consumption, answer) and the date with the time.
2. Submit the result to the collaboration registry (https://hidra-smart-core.com/colaborare) or open an Issue using the "Evaluator report" template.
3. Criticism, bugs and reproduced figures are recorded publicly, unfiltered.

## Resources

- Public contract v1: https://hidra-smart-core.com/api-repo/CONTRACT.md
- The verification script, as served now: https://hidra-smart-core.com/api-repo/verify.mjs
- The platform: https://github.com/bogdanstancu1119-maker/psie-arca
- Public journal, including failures: https://hidra-smart-core.com/jurnal
- DOI archive (115 records in the registry; example): https://doi.org/10.5281/zenodo.25667056

---

Text drafted by Google Gemini on 27 December 2026; the commands and figures were verified against the published endpoint the same day. The figures can be reproduced by running the script. What was not measured is declared missing.
