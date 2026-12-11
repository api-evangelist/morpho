# Morpho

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

Morpho is an open DeFi credit network enabling permissionless lending and borrowing of digital assets. The Morpho API provides a GraphQL-based interface to access comprehensive onchain and offchain data from the Morpho ecosystem in real time, covering Morpho Markets, Morpho Vaults, user positions, collateral, liquidations, rewards, and historical analytics across Ethereum, Base, Arbitrum, and other supported chains. The API is publicly accessible without authentication and includes a companion TypeScript SDK suite for application integration.

**Areas:** DeFi · Lending · Borrowing · Collateral · Liquidations · Rewards · Markets · Vault · Web3

## Morpho on APIs.io

Everything profiled for Morpho is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/morpho/](https://apis.io/providers/morpho/)** — or go straight to one of the APIs or properties below.

### APIs (24)

- [Morpho Markets API](https://apis.io/apis/morpho/markets-api/) — GraphQL queries for Morpho Blue lending markets — retrieve market parameters (loan asset, collateral asset, LLTV, oracle, IRM), real-time state metrics…
- [Morpho Vaults API](https://apis.io/apis/morpho/vaults-api/) — GraphQL queries for Morpho Vaults (MetaMorpho V1 and V2) — discover vault addresses, symbols, and assets; retrieve total deposits, liquidity, share price,…
- [Morpho Positions API](https://apis.io/apis/morpho/positions-api/) — GraphQL queries for individual user positions across Morpho Markets and Vaults — query marketPositions for collateral, borrow assets, supply shares, and USD…
- [Morpho Liquidations API](https://apis.io/apis/morpho/liquidations-api/) — GraphQL queries for liquidation events on Morpho Markets — filter marketTransactions by type Liquidation to retrieve seized collateral amounts, repaid loan…
- [Morpho Rewards API](https://apis.io/apis/morpho/rewards-api/) — GraphQL queries for Morpho rewards and incentive campaigns — retrieve supply and borrow reward APRs per asset, campaign details, and user-level reward…
- [Morpho Public Allocator API](https://apis.io/apis/morpho/public-allocator-api/) — GraphQL queries for the Morpho Public Allocator — retrieve allocator addresses and configurations, query total reallocatable liquidity and market available…
- [Morpho Historical Data API](https://apis.io/apis/morpho/historical-api/) — GraphQL time-series queries for historical market and vault state — query historicalState on markets or vaults with configurable startTimestamp,…
- [Morpho Actions API](https://apis.io/apis/morpho/morpho-actions-api/) — The Actions API from Morpho, for actions.
- [Morpho Blocks API](https://apis.io/apis/morpho/morpho-blocks-api/) — The Blocks API from Morpho, for blocks.
- [Morpho Blue API](https://apis.io/apis/morpho/morpho-blue-api/) — The Blue API from Morpho, for blue.
- [Morpho Books API](https://apis.io/apis/morpho/morpho-books-api/) — A book is the set of takeable offers for a single market, split into bid and ask sides; each market has exactly one book. A takeable offer is an offer that…
- [Morpho Chains API](https://apis.io/apis/morpho/morpho-chains-api/) — The Chains API from Morpho, for chains.
- [Morpho Curators API](https://apis.io/apis/morpho/morpho-curators-api/) — The Curators API from Morpho, for curators.
- [Morpho Markets API](https://apis.io/apis/morpho/morpho-markets-api/) — A **Midnight market** defines a fixed-rate lending venue: one loan token, one maturity timestamp, optional entry/liquidator gates, and a sorted collateral…
- [Morpho Mempool API](https://apis.io/apis/morpho/morpho-mempool-api/) — Endpoints for validating mempool submissions before they are indexed and reading the rules used to accept offers.
- [Morpho Midnight API](https://apis.io/apis/morpho/morpho-midnight-api/) — The Midnight API from Morpho, for midnight.
- [Morpho Offer Groups API](https://apis.io/apis/morpho/morpho-offer-groups-api/) — Offer groups for a user, filtered by lifecycle. ### Response The `statuses` query accepts `scheduled`, `active`, `filled`, `expired`, and `cancelled` with…
- [Morpho Oracles API](https://apis.io/apis/morpho/morpho-oracles-api/) — The Oracles API from Morpho, for oracles.
- [Morpho Positions API](https://apis.io/apis/morpho/morpho-positions-api/) — A **Midnight position** is a user's current state on a given market: credit, debt, pending fee, loss factor, collateral balances, and — when available —…
- [Morpho Token API](https://apis.io/apis/morpho/morpho-token-api/) — The Token API from Morpho, for token.
- [Morpho Tokens API](https://apis.io/apis/morpho/morpho-tokens-api/) — The Tokens API from Morpho, for tokens.
- [Morpho Transactions API](https://apis.io/apis/morpho/morpho-transactions-api/) — A **Midnight transaction** item is one economic action that changed a market or account. One onchain transaction can appear as multiple API items when it…
- [Morpho Vaults V1 API](https://apis.io/apis/morpho/morpho-vaults-v1-api/) — The Vaults V1 API from Morpho, for vaults v1.
- [Morpho Vaults V2 API](https://apis.io/apis/morpho/morpho-vaults-v2-api/) — The Vaults V2 API from Morpho, for vaults v2.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### GraphQL (1)

GraphQL schemas.

- [Morpho GraphQL API](https://apis.io/graphqls/morpho/morpho-graphql/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [morpho](https://apis.io/servers/morpho/morpho/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Morpho Agentic Access](https://apis.io/agentic-access/morpho/morpho-agentic-access/)

#### JSON Schema (12)

The data models the API reads and writes.

- [GetV0BlueMarketsMarketselectorResponse](https://apis.io/schemas/morpho/morpho-get-v0-blue-markets-marketselector-response/)
- [GetV0BlueMarketsResponse](https://apis.io/schemas/morpho/morpho-get-v0-blue-markets-response/)
- [GetV0BlueMarkets10Xfff1970C0Ffae288764186Fbb38A9171A17E98676](https://apis.io/schemas/morpho/morpho-get-v0-blue-markets10-xfff1970-c0-ffae288764186-fbb38-a9171-a17-e98676/)
- [GetV0TokensTokenselectorResponse](https://apis.io/schemas/morpho/morpho-get-v0-tokens-tokenselector-response/)
- [OfferGroupsByGroupResponse](https://apis.io/schemas/morpho/morpho-offer-groups-by-group-response/)
- [OfferGroupsResponse](https://apis.io/schemas/morpho/morpho-offer-groups-response/)
- [PostV0ActionsVaultsV2VaultselectorDepositRequest](https://apis.io/schemas/morpho/morpho-post-v0-actions-vaults-v2-vaultselector-deposit-request/)
- [PostV0ActionsVaultsV2VaultselectorDepositResponse](https://apis.io/schemas/morpho/morpho-post-v0-actions-vaults-v2-vaultselector-deposit-response/)
- [VaultV2AllocationsResponse](https://apis.io/schemas/morpho/morpho-vault-v2-allocations-response/)
- [VaultV2CapsHistoryResponse](https://apis.io/schemas/morpho/morpho-vault-v2-caps-history-response/)
- [VaultV2PendingGovernanceActionsResponse](https://apis.io/schemas/morpho/morpho-vault-v2-pending-governance-actions-response/)
- [VaultV2RootResponse](https://apis.io/schemas/morpho/morpho-vault-v2-root-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Morpho Context](https://apis.io/jsonld/morpho/morpho-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Morpho API Rules](https://apis.io/rules/morpho/morpho-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Morpho Authentication](https://apis.io/security/morpho/morpho-authentication/)
- [Morpho Domain Security](https://apis.io/security/morpho/morpho-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Plans](https://apis.io/plans/morpho/plans/)

#### Rate limits (1)

Published request limits.

- [Rate Limits](https://apis.io/rate-limits/morpho/rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Finops](https://apis.io/finops/morpho/finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://morpho.org/)
- [Documentation](https://docs.morpho.org/)
- [Getting started](https://docs.morpho.org/developers/agents/mcp)
- [API reference](https://docs.morpho.org/api/)
- [Support](https://help.morpho.org/)
- [Changelog](https://docs.morpho.org/developers/api/changelog/)
- [Blog](https://morpho.org/blog/)
- [Security](https://morpho.org/blog/category/security)
- [Terms of service](https://morpho.org/legal-notice)
- [Privacy policy](https://morpho.org/privacy-policy)

## API Evangelist rating

**Kin Score 25.8** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 80.0 |
| Contract quality | 45.1 |
| Contract governance | 0.0 |
| Operational transparency | 16.7 |
| Developer ergonomics | 28.6 |
| Access clarity | 4.3 |

**Agent readiness 23.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | half (partial credit) |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 0.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/morpho/](https://apis.io/providers/morpho/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Morpho: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/morpho/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
