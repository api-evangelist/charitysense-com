# CharitySense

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

CharitySense is a product of Osci Labs LLC (US) with two public surfaces. charitysense.com is an edge-AI verification platform that plugs into cameras already installed at funded hospitals, schools, water wells and orphanages, processes video on-device, and gives donors, foundations, NGOs and governments live dashboards proving a funded project is actually running. data.charitysense.com is CharitySense Data, an agent-ready nonprofit due-diligence API over public IRS Form 990 filings for U.S. nonprofits: charity search, bounded profile pages with lazily fetched sections, filing history, money-network and grant-flow evidence, related-organization discovery, durable AI research jobs, dataset statistics and a paid assistant, described by an OpenAPI 3.1.0 contract at https://data.charitysense.com/openapi.yaml. It also runs an official hosted MCP server (Streamable HTTP) at https://data.charitysense.com/mcp, listed in the official MCP Registry as io.github.oscilabs/charitysense, and serves an RFC 9727 API catalog, an A2A agent card, mcp.json and llms.txt.

**Areas:** Non-Profit · Charities · Due Diligence · IRS Form 990 · Donor Research · Grants · Philanthropy · Open Data · Agents · A2A · Impact Verification · Edge AI

## CharitySense on APIs.io

Everything profiled for CharitySense is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/charitysense-com/](https://apis.io/providers/charitysense-com/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [CharitySense Dataset API](https://apis.io/apis/charitysense-com/charitysense-com-dataset-api/) — Service health and published dataset statistics. Statistics and top lists consume the Advanced allowance.
- [CharitySense Discovery API](https://apis.io/apis/charitysense-com/charitysense-com-discovery-api/) — Identity search and related-organization discovery.
- [CharitySense Profiles API](https://apis.io/apis/charitysense-com/charitysense-com-profiles-api/) — Canonical overlay profile and filing resources.
- [CharitySense Usage API](https://apis.io/apis/charitysense-com/charitysense-com-usage-api/) — Authenticated token allowance and UTC-day usage.
- [CharitySense Assistant API](https://apis.io/apis/charitysense-com/charitysense-com-assistant-api/) — Paid Advanced operations. Each request consumes the token's daily Advanced allowance.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [charitysense-data](https://apis.io/servers/charitysense-com/charitysense-data/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [CharitySense Agentic Access](https://apis.io/agentic-access/charitysense-com/charitysense-com-agentic-access/)

#### JSON Schema (20)

The data models the API reads and writes.

- [AgentFeedbackRequest](https://apis.io/schemas/charitysense-com/charitysense-com-agent-feedback-request/)
- [AssistantCapabilities](https://apis.io/schemas/charitysense-com/charitysense-com-assistant-capabilities/)
- [AssistantChatRequest](https://apis.io/schemas/charitysense-com/charitysense-com-assistant-chat-request/)
- [AwardList](https://apis.io/schemas/charitysense-com/charitysense-com-award-list/)
- [CharityPage](https://apis.io/schemas/charitysense-com/charitysense-com-charity-page/)
- [CharityQuestionRequest](https://apis.io/schemas/charitysense-com/charitysense-com-charity-question-request/)
- [CharitySection](https://apis.io/schemas/charitysense-com/charitysense-com-charity-section/)
- [CohortFunderList](https://apis.io/schemas/charitysense-com/charitysense-com-cohort-funder-list/)
- [DiligenceSummary](https://apis.io/schemas/charitysense-com/charitysense-com-diligence-summary/)
- [DiscoveryResults](https://apis.io/schemas/charitysense-com/charitysense-com-discovery-results/)
- [FeedbackResult](https://apis.io/schemas/charitysense-com/charitysense-com-feedback-result/)
- [FunderList](https://apis.io/schemas/charitysense-com/charitysense-com-funder-list/)
- [GranteeList](https://apis.io/schemas/charitysense-com/charitysense-com-grantee-list/)
- [Health](https://apis.io/schemas/charitysense-com/charitysense-com-health/)
- [QuestionResult](https://apis.io/schemas/charitysense-com/charitysense-com-question-result/)
- [SearchResults](https://apis.io/schemas/charitysense-com/charitysense-com-search-results/)
- [Stats](https://apis.io/schemas/charitysense-com/charitysense-com-stats/)
- [SubawardList](https://apis.io/schemas/charitysense-com/charitysense-com-subaward-list/)
- [TopLists](https://apis.io/schemas/charitysense-com/charitysense-com-top-lists/)
- [UsageSummary](https://apis.io/schemas/charitysense-com/charitysense-com-usage-summary/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Charitysense Com Context](https://apis.io/jsonld/charitysense-com/charitysense-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [CharitySense Data Api Overlay](https://apis.io/overlays/charitysense-com/charitysense-com-data-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [CharitySense API Rules](https://apis.io/rules/charitysense-com/charitysense-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [CharitySense Authentication](https://apis.io/security/charitysense-com/charitysense-com-authentication/)
- [CharitySense Domain Security](https://apis.io/security/charitysense-com/charitysense-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [CharitySense Plans Pricing](https://apis.io/plans/charitysense-com/charitysense-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [CharitySense Rate Limits](https://apis.io/rate-limits/charitysense-com/charitysense-com-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [CharitySense Finops](https://apis.io/finops/charitysense-com/charitysense-com-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://charitysense.com/)
- [Documentation](https://data.charitysense.com/developers)
- [Getting started](https://data.charitysense.com/agents)
- [API reference](https://data.charitysense.com/docs)
- [Pricing](https://data.charitysense.com/INSTRUCTIONS_FOR_AGENTS.md)
- [Support](https://data.charitysense.com/contact)
- [Blog](https://charitysense.com/insights)
- [Privacy policy](https://data.charitysense.com/privacy)

## API Evangelist rating

**Kin Score 47.6** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 49.5 |
| Contract governance | 18.2 |
| Operational transparency | 31.6 |
| Developer ergonomics | 58.9 |
| Access clarity | 42.1 |

**Agent readiness 33.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |

**Regulatory alignment 20.6** — Government & Public Sector

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/charitysense-com/](https://apis.io/providers/charitysense-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for CharitySense: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/charitysense-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
