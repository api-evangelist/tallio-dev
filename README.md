# Tallio

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Tallio provides a unified API for e‑invoicing, allowing software to send a single document that Tallio routes through the merchant’s licensed e‑invoicing provider. Initially supporting Greece and France, it offers sandbox keys for testing, webhook notifications, and a comprehensive OpenAPI specification at https://tallio.dev/api/v1/openapi.json.

**Areas:** e‑invoicing · API · Greece · France · tax authority · software integration · sandbox

## Tallio on APIs.io

Everything profiled for Tallio is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tallio-dev/](https://apis.io/providers/tallio-dev/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [Tallio Connections API](https://apis.io/apis/tallio-dev/tallio-dev-connections-api/) — A merchant's credentials for one provider, in one mode.
- [Tallio Documents API](https://apis.io/apis/tallio-dev/tallio-dev-documents-api/) — Preview and issue fiscal documents.
- [Tallio Events API](https://apis.io/apis/tallio-dev/tallio-dev-events-api/) — What happened in your account, kept for polling and catching up.
- [Tallio Keys API](https://apis.io/apis/tallio-dev/tallio-dev-keys-api/) — The API key a request is made with.
- [Tallio Logs API](https://apis.io/apis/tallio-dev/tallio-dev-logs-api/) — Your requests to the API and the calls Tallio made to providers for you.
- [Tallio Lookups API](https://apis.io/apis/tallio-dev/tallio-dev-lookups-api/) — Check a VAT number against a public registry.
- [Tallio Merchants API](https://apis.io/apis/tallio-dev/tallio-dev-merchants-api/) — The businesses that issue documents under your account.
- [Tallio Meta API](https://apis.io/apis/tallio-dev/tallio-dev-meta-api/) — This API's own description.
- [Tallio Privacy API](https://apis.io/apis/tallio-dev/tallio-dev-privacy-api/) — Erase a customer's personal data when they ask.
- [Tallio Stores API](https://apis.io/apis/tallio-dev/tallio-dev-stores-api/) — Online stores: connecting one to Tallio, the orders it sends and the documents they become.
- [Tallio Webhooks API](https://apis.io/apis/tallio-dev/tallio-dev-webhooks-api/) — Endpoints that receive your events, signed.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Tallio Dev Webhooks](https://apis.io/asyncapis/tallio-dev/tallio-dev-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Tallio Agentic Access](https://apis.io/agentic-access/tallio-dev/tallio-dev-agentic-access/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tallio Dev Context](https://apis.io/jsonld/tallio-dev/tallio-dev-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Tallio API Rules](https://apis.io/rules/tallio-dev/tallio-dev-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Tallio Authentication](https://apis.io/security/tallio-dev/tallio-dev-authentication/)
- [Tallio Domain Security](https://apis.io/security/tallio-dev/tallio-dev-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Tallio Plans Pricing](https://apis.io/plans/tallio-dev/tallio-dev-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://tallio.dev)
- [Documentation](https://tallio.dev/docs)
- [API reference](https://tallio.dev/api/v1/openapi.json)
- [Pricing](https://tallio.dev/pricing)
- [Security](https://tallio.dev/security)
- [Terms of service](https://tallio.dev/terms)
- [Privacy policy](https://tallio.dev/privacy)

## API Evangelist rating

**Kin Score 55.4** — strong · rubric 0.30.0 · scored 2026-12-10

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 64.6 |
| Contract governance | 79.1 |
| Operational transparency | 16.7 |
| Developer ergonomics | 35.0 |
| Access clarity | 59.1 |

**Agent readiness 57.1** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tallio-dev/](https://apis.io/providers/tallio-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Tallio: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tallio-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
