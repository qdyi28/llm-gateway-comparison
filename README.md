# LiteLLM Alternative: How to Pick a Safer, Cheaper LLM Gateway After the Supply Chain Attacks — Fees, Hosting and Tracing Compared

LiteLLM had two malicious releases pushed to PyPI this year, both carrying credential-stealing payloads. That single fact sent thousands of developers searching for alternatives, and it's the right instinct — a gateway library runs inside your process with your API keys. But "alternative" means four different things depending on which LiteLLM you actually use: the Python library, the self-hosted proxy, or the dependency some framework installed for you without your knowledge. This article covers all four routes, the real fee math behind each "no markup" claim, and where a routed gateway like [Vynaris](https://vynaris.com/?via=i7m8f9h4) earns its keep versus where it doesn't.

## The decision in 60 seconds

- **You use LiteLLM as a Python library.** Switch to the providers' official SDKs if you call two or three providers. If you want one interface across many, any-llm, aisuite or RouteHub cover it with smaller footprints.
- **You run the LiteLLM proxy** for budgets, virtual keys and team management. Bifrost, MLflow AI Gateway or Portkey's open-source gateway replace it on your own infrastructure.
- **You don't want to run anything.** OpenRouter, Vercel AI Gateway or Cloudflare AI Gateway host it for you.
- **Your bill is large because agents call expensive models when cheap ones would do.** A router that picks the model per request — Requesty at a flat 5%, or Vynaris at 3% dropping to 1% after your first $500 a month — attacks the bill itself, not the fee.
- **You use the proxy's admin UI, blocking budgets or 100+ provider reach heavily.** Staying on LiteLLM is a legitimate answer. Pin your versions hard and skip the details below at your own risk.

## Vynaris pricing, current as of the official site

Vynaris is an API gateway and router, not a self-hosted library, so its pricing works differently from LiteLLM's free proxy. Every request bills at the original provider list price of the model that actually served it, plus a routing fee: 3% on your first $500 of monthly usage, 1% after that. A $500 top-up switches you to the 1% rate immediately for that calendar month. Prepaid credit never expires, and when your balance hits zero, requests stop — there are no overages to wake up to.

| Plan | Price | Billing | What you get | Buy |
| --- | --- | --- | --- | --- |
| Pay-as-you-go router | No subscription; top-ups from $20 | One-time credit, no expiry | List-price billing + 3%/1% routing fee; per-request receipt showing model, provider cost and final charge | [ Create a Vynaris account](https://vynaris.com/?via=i7m8f9h4) |
| S | $20/month | Monthly; adds $20 of API credit, rolls over | Same router, credit auto-renews | [ Start on the S plan](https://vynaris.com/?via=i7m8f9h4) |
| L | $50/month | Monthly; adds $50 of credit, rolls over | S, plus access to the hosted uncensored models at per-token rates; Monero payment available (+20%) | [ Get the L plan](https://vynaris.com/?via=i7m8f9h4) |
| XL | $150/month | Monthly; adds $150 of credit, rolls over | L at higher credit volume; hosted uncensored models; Monero (+20%) | [ Get the XL plan](https://vynaris.com/?via=i7m8f9h4) |

The hosted models, available on L and XL, are reduced-refusal variants intended for authorized security testing: Qwen3.6-35B-A3B at $1 per million input / $5 output tokens, Qwen3.8-27B at $1 / $7, DeepSeek-V4-Flash at $2 / $11, and GLM-5.3 at $5 / $20 — all 128K context, OpenAI-compatible, with no prompt or output retention. Payment runs through a merchant-of-record partner by card, local methods or stablecoins; Monero on the $50 and $150 plans goes direct at a 20% surcharge.

## What actually happened to LiteLLM, and why it matters for this choice

The March 24 incident shipped malicious versions 1.82.7 and 1.82.8 to PyPI. Attackers compromised the Trivy scanner in LiteLLM's CI workflow, and the packages were live for roughly 40 minutes before PyPI quarantined them — during which PyPI's own incident report counts more than 119,000 downloads. Version 1.82.8 was the nastier one: it installed a `litellm_init.pth` file that Python executes at interpreter startup, so the stealer could fire without LiteLLM ever being imported. The team traced the compromise, rebuilt the pipeline, and released clean versions starting at 1.83.0.

October 21 was worse. Version 1.107.0 sat on PyPI from 11:39 to 13:23 UTC — about two hours — with compromised Docker tags (`v1.107.0`, `latest`, `main-latest`, `main-stable`) live from 11:46 to 14:20 UTC, carrying credential-stealing and remote-code-execution payloads. Microsoft's analysis found that merely starting Python in an affected environment could trigger the payload. LiteLLM's investigation traced the entry point to an administrative key committed to a public repository on May 27; the attacker then redirected the release pipeline to a fork and approved the production gate. Enterprise customers on the private release were unaffected.

Beyond the breaches, the GitHub repository lists 18 published security advisories as of late October — 5 rated critical. And a February scan by Wiz found that 9.6% of 3,074 publicly visible LiteLLM proxy instances accepted the example master key `sk-1234` or required no authentication at all. A gateway holding production API keys is exactly the asset you don't want exposing like that.

None of this makes LiteLLM unusual among open-source projects — supply chain attacks can hit anyone. What it does make clear is that the question isn't "is LiteLLM bad code," it's "how much attack surface and how much governance does the thing holding my keys have." On that question, the size of the dependency tree matters, and here LiteLLM is heavy: one benchmark by the RouteHub team measured `import litellm` at a median 1,235 ms loading 2,502 modules across 58 installed packages (168.5 MiB). Every one of those packages runs with your API keys.

## Where LiteLLM still wins

Fairness before rankings. LiteLLM's proxy has the widest feature set in this category: 100+ providers, virtual keys, spend logging, team management, an admin UI, an MCP gateway with tool permissions, and an MIT core. Budgets can *block* requests rather than just report (though enforcement requires a database). Some guardrail integrations sit behind the Enterprise license. If your team leans on any of that, the alternatives below don't have full equivalents yet, and a rushed migration is its own risk.

## Replacing the LiteLLM library

**Official provider SDKs** are the underrated answer. OpenAI's SDK, Anthropic's SDK, Google's — you lose one-line model switching and gain smaller dependencies maintained by the companies whose APIs they call, with new features the day they ship. The cost is a thin adapter of your own, usually a few hundred lines. If you'd rather keep an abstraction, three options stand out:

- **any-llm** (Mozilla.ai) sits on top of official SDKs, covers 50+ providers including Bedrock and Vertex AI, and its releases carry PyPI provenance attestations — a real differentiator post-incident. Use the client class, not the module-level functions; in RouteHub's benchmark the client added 210 µs per OpenAI call while the module functions rebuilt the provider client every call at a cost of over 13 ms on the Anthropic route.
- **RouteHub** is a drop-in for LiteLLM's SDK functions with the same names and module paths. Its own benchmark reports a 3.2 ms import against LiteLLM's 1,235 ms, 9 µs of per-call overhead against 647 µs, and 21 installed packages. Those are the vendor's numbers, not mine — but even discounted, the direction is clear, and the design (fewer modules, less code with key access) is sound. One gap: it doesn't reach the provider count LiteLLM does, and at very high async concurrency LiteLLM's aiohttp transport outpaced it in the same tests.
- **aisuite** suits simple scripts with a plain interface, automatic tool calling and MCP support.

## Replacing the LiteLLM proxy (self-hosted)

- **Bifrost** (Maxim) is a Go gateway, Apache 2.0, around 9,400 GitHub stars, with one OpenAI-compatible API over 23+ providers, fallbacks, load balancing, virtual keys, budgets, rate limits, semantic caching and an MCP gateway. It runs with a single `npx` command or Docker. The maintainers claim under 200 µs of added overhead at 5,000 requests per second — vendor benchmark again — and it's the most actively developed of the self-hosted options, with more than 100 commits in the month to early November. Some controls are licensed as Enterprise.
- **MLflow AI Gateway** has the strongest governance story: Apache 2.0, Linux Foundation–governed, self-hostable or managed. MLflow's own benchmark puts its median gateway overhead at 28.6 ms against LiteLLM's 56.7 ms, with 67% higher throughput (598 vs 358 req/s). Its real advantage is native tracing — every gateway request is captured as an MLflow trace automatically, so cost, usage and evaluation live in one platform. LiteLLM needs external callback handlers for that. The trade: MLflow is a full platform, which is a lot of machinery if you only want a proxy.
- **Portkey's open-source gateway** (MIT, TypeScript, ~13,300 stars) covers routing, fallbacks, retries, guardrails and caching. Caution before you adopt it: the repository's latest release dates from January, its main branch sat untouched from May, and a 2.0 that merges the enterprise gateway into open source was promised but not shipped when last checked. The hosted Portkey Cloud is actively developed. Check the repo's pulse yourself before committing.

## Replacing the gateway entirely (managed)

OpenRouter gives you one API and one bill for hundreds of models, billed at the provider's list price — the fee hides in a 5.5% cut on credit purchases on the Standard plan (8% on Business), with $25,000 a month of bring-your-own-key usage free before a 5% fee kicks in. Prompts and completions aren't logged by default and zero data retention is enforceable. Vercel AI Gateway passes through provider prices with zero token markup and BYOK included. Cloudflare AI Gateway keeps core features free on all plans, with unified billing passing provider rates through and a 5% fee on credit purchases. Requesty, another managed option, covers 600+ models behind one OpenAI-compatible API and adds a flat 5% on top of model costs.

## The router category, and where Vynaris fits

All the gateways above pass your requests through at whatever model you asked for. Routers change the model. Vynaris routes each request to a cheaper model when its evaluations say the quality holds, and every response header plus an exportable ledger names the model that served it, the provider cost, the Vynaris fee and the final charge. That receipt-per-request design is what makes the savings auditable rather than a marketing claim — you can check each routing decision against your own quality bar.

The fee math, normalized to the same underlying spend:

| Monthly inference spend | Vynaris fee | OpenRouter (5.5% on credits) | Requesty (5%) |
| --- | --- | --- | --- |
| $100 | $3 | $5.50 | $5 |
| $1,000 | $20 | $55 | $50 |
| $10,000 | $110 | $550 | $500 |

Two honest footnotes from Vynaris's own fee audit. First, it loses on pure fee at high steady spend: a flat plan beats it above roughly $3,900 a month, and one $79 flat-fee observability plan beats it above about $6,900. Flat plans are a tax at small spend — $79 to route $100 of usage is an 79% surcharge — but a bargain at $10,000. Second, and more important: a fee audit holds the bill constant, which misses the point of routing. If a router moves 30% of a $10,000 bill to right-sized cheaper models, that's $3,000 saved against a fee gap measured in tens of dollars. Routing savings, where they're real for your workload, dwarf fee differences by an order of magnitude.

Now the caveats, plainly. Vynaris is in early beta, the savings figures on its homepage are the vendor's own, and live routing statistics hadn't been published when checked. The routing fee sits on top of the model price, so if routing rarely picks a cheaper model for your workload, you pay slightly more than calling the provider directly. Your traffic passes through a third party, which matters for compliance-bound teams. And if you always need one specific model, routing is the wrong tool. Prepaid credit does cap your exposure — no subscription to cancel, no overage to dispute — but if you need an established vendor with a track record and paperwork, skip it. Everyone else running agents on OpenAI- or Anthropic-compatible APIs gets a genuinely low-risk trial: [👉 sign up and run your own numbers](https://vynaris.com/?via=i7m8f9h4), because the per-request receipts let you verify the savings claim against your actual traffic instead of trusting the homepage.

## Should you switch after the incidents — and how to stay safe either way

If you're still on LiteLLM, first check exposure before anything else. Your environment is affected if you installed `litellm==1.107.0` or used an unpinned pip version during the October 21 PyPI window (11:39–13:23 UTC), or pulled any of the four compromised Docker tags during 11:46–14:20 UTC — including images pulled then and run later from a local cache or internal mirror. Check image digests against LiteLLM's incident notice. March's affected versions are 1.82.7 and 1.82.8. If you ran an affected artifact, follow LiteLLM's incident instructions: isolate and rebuild the environment, and rotate every credential it could reach. Collect evidence from a known-clean system, and don't invoke Python, pip or the affected interpreter while doing it.

Then harden whatever you run, gateway or no gateway:

1. Pin exact versions in a lockfile, and container images by digest — never `latest`.
2. Verify provenance where it exists. PyPI shows an attestation on each file's page and the `pypi-attestations` tool checks a package against its source repository; for npm, `npm audit signatures`. As of early November, LiteLLM's PyPI releases carried no provenance attestations.
3. Delay upgrades by a few days. Both LiteLLM compromises were pulled within hours; a short lag is cheap insurance.
4. Scope the keys your gateway holds per provider and per environment, so a compromise means a rotation, not an incident.
5. Inventory indirect installs — coding agents, review bots and frameworks that pull LiteLLM in as a dependency you never chose.

When you do migrate, changing the base URL is not the whole job. Inventory the behavior behind each LiteLLM model name first: an alias can carry a routing decision, so swapping it for a bare model ID can change which provider receives the request and what happens on failure. Map fallbacks and rate limits deliberately rather than discovering them in production.

## Quick answers

**Is LiteLLM safe to use now?** The team released clean builds from a rebuilt pipeline after both incidents and published post-incident security changes. The code isn't the problem; the track record and the missing release provenance are legitimate concerns for infrastructure holding your keys. Pin versions and minimize the dependency tree regardless of what you choose.

**What's the cheapest LiteLLM alternative?** Direct provider SDKs cost nothing beyond your own adapter. Among managed options, Vercel has zero token markup; OpenRouter, Cloudflare and Requesty charge 5–5.5% in various forms; Vynaris is 3% up to $500 a month, 1% after — cheapest of the percentage-fee gateways at low spend, and it can go negative in net cost if routing shifts enough of your traffic to cheaper models.

**Is Vynaris worth trying?** If you run agents on OpenAI- or Anthropic-compatible APIs, the prepaid model makes the experiment nearly free — you can't overspend, and the per-request ledger tells you within days whether the router is actually saving you money. If you need compliance paperwork, one fixed model, or a self-hosted gateway inside your network, Bifrost or MLflow on your own infrastructure is the better path.

The unglamorous truth about this whole category: the fee differences are noise, the security posture and the dependency surface are signal, and the only savings that really move a bill come from routing to right-sized models. Test the router against your own receipts — [👉 that's exactly what Vynaris is built to show you](https://vynaris.com/?via=i7m8f9h4).
