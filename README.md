# Rob · Software engineer

I build Python services, geospatial applications and simulations. I use AI coding tools to explore implementations, then check the results against explicit failure cases.

**How I organized this portfolio**

I used AI to group related projects and frame each one around an engineering question. For example, “Can two tenants share a cached response?” leads directly to the Layer8 code and the test that checks how it separates tenants.

## Two Python projects to explore

### [Layer8 Adaptive by SALTI8](https://github.com/robs46859-eng/layer8) · API gateway

Two tenants submit the same prompt. Can the second request reuse the first tenant’s response? I put authentication and policy checks before the cache lookup and include tenant identity in the cache key. The gateway records both hits and misses.

[Follow a request](https://github.com/robs46859-eng/layer8/blob/main/app/core/pipeline.py) · [Inspect the cache-key test](https://github.com/robs46859-eng/layer8/blob/main/tests/test_pipeline.py#L65) · [Reproduce the 163-test run](https://github.com/robs46859-eng/layer8#reproduce-the-checks)

### [Cthulhu Daemon](https://github.com/robs46859-eng/arkham-creeper) · Code assurance

A reviewer that always passes is easy to build. To check that mine catches mistakes, I ran identical probes against a reference service and two variants with deliberately broken access checks. The probes caught three tenant violations and two consent violations. The service treats incoming source as data.

[Read the negative controls](https://github.com/robs46859-eng/arkham-creeper/blob/main/tests/test_rehearse.py) · [Inspect the saved report](https://github.com/robs46859-eng/arkham-creeper/blob/main/docs/demo/report.json) · [Run 69 tests and 18 simulation checks](https://github.com/robs46859-eng/arkham-creeper#run-locally)

## Applied engineering

| Project | Engineering question | Evidence |
| --- | --- | --- |
| [Thrifty](https://github.com/robs46859-eng/thrifty) · TypeScript | How do overlapping city searches preserve one identity for a place? | [Geospatial and data quality tests](https://github.com/robs46859-eng/thrifty/blob/main/tests/discovery.test.ts) |
| [Millbrook Crossing](https://github.com/robs46859-eng/robs46859-eng/blob/main/millbrook.md) · C# and Unity | How can I check a playable route without rendering the course? | [Three-hole simulation study](https://github.com/robs46859-eng/robs46859-eng/blob/main/millbrook.md#what-i-verified) |
| [SEMU Bid Radar](https://github.com/robs46859-eng/getsemu-bid-radar) · Node.js | What happens if an engineering firm submits the same signup twice? | [Consent and storage checks](https://github.com/robs46859-eng/getsemu-bid-radar#verification-and-limits) |
| [Denver Afterhours](https://github.com/robs46859-eng/flash) · JavaScript | How can a parser tell a deposit from the advertised price? | [Regression examples](https://github.com/robs46859-eng/flash/blob/main/tests/additions.test.mjs) |
