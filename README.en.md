# Pricing Model Sim

[中文](README.md) · [Project index](https://github.com/AndyZhang666666/AndyZhang666666/blob/main/PROJECTS.en.md) · [Live demo](https://andyzhang666666.github.io/pricing-model-sim/)

**After a switch to subscriptions, are we still comparing the same people?**

Hold the starting cohort and retention curve fixed. Compare unlocks, subscriptions and a hybrid over 12 months. Vary one parameter to find where their ranking changes. A month-end switch starts billing next month. No payback within this window says nothing about later months.

This is a conditional model. Run `npm run test-model` to check the calculation and its boundaries.

![Actual Pricing Model Sim interface](docs/assets/pricing-preview.jpg)

<!-- github-evidence-20261031 -->

[Design decisions](docs/DECISIONS.md) · [Validation records](docs/VALIDATION.md) · [PR core checks](https://github.com/AndyZhang666666/pricing-model-sim/actions/workflows/checks.yml)

## Three payment models, one starting cohort

- Fix the starting cohort before tracing unlocks, subscriptions and exits.
- A user who switches or leaves cannot repeatedly reappear in the original pool.
- Change one field per sweep while retaining all other inputs.

## Walkthrough

1. Choose a retention preset or enter your own retention and payment assumptions.
2. Compare three mechanisms and inspect monthly populations, channel revenue and discounted payback.
3. Sweep one assumption and export inputs, model version and results.

## Run mode and limits

A conditional revenue model requiring no key. Price changes do not automatically affect conversion or retention. Inputs are uncalibrated, so rankings are not market-optimal prices.

The examples support product reasoning, not measured business outcomes. Inspect population definitions, costs and uncalibrated assumptions before applying the result to a real experiment.

## Develop locally

```sh
npm ci
npm run dev
```

Open `http://localhost:3000/pricing-model-sim/`. The repository base path is part of the URL.

## Reproduce the core checks

```sh
npm run test-model
npm run sanity
npm run build
```

These commands are provided for reproduction; this documentation update did not run a new model benchmark.

## Documentation

- [Product scope](docs/PRD.md)
- [Model assumptions](docs/ASSUMPTIONS.md)
- [Design decisions](docs/DECISIONS.md)
- [Validation records](docs/VALIDATION.md)
- [Implementation details and original records, Chinese](README.md)

Use the repository’s existing licence and notices. This update does not change usage rights.

[PR core checks](https://github.com/AndyZhang666666/pricing-model-sim/actions/workflows/checks.yml) reuse the deterministic checks and static build. Only the main-branch Pages workflow deploys.
