# Tractus-X data exchange: local walkthrough

Two companies exchange one piece of **Industry Core** data under a contract, the Catena-X way:
**Bob (provider, BPNL000000000001)** offers a submodel, and **Alice (consumer, BPNL000000000002)** finds it, signs a contract and fetches it.
Everything runs locally on the **Tractus-X EDC 1.0 stack** (`edc-1.0-stack/`): two Tractus-X connectors ported to Eclipse EDC 1.0.0-RC8 (Management API v4), IdentityHub and IssuerService 1.0, siglet as data plane. The umbrella version of this walkthrough is `bruno/tractusx-local-data-exchange`.

## How to use it
1. Select the environment **edc10-local** (top right).
2. Either click **Runner → Run** (all 18 requests, about 20 s), or go **request by request** with *Send*. Each request's **Docs** tab explains it.
3. After each Send, open **Tests** to see what was checked.

## The picture

```
            BOB (provider)                                      ALICE (consumer)
 ┌───────────────────────────────┐                     ┌───────────────────────────────┐
 │ IdentityHub (wallet)          │◄─── DCP: verify ───►│ IdentityHub (wallet)          │
 │  Membership, BPN, Framework,  │    credentials      │  Membership, BPN, Framework,  │
 │  UsagePurpose credentials     │                     │  UsagePurpose credentials     │
 ├───────────────────────────────┤                     ├───────────────────────────────┤
 │ EDC control plane             │◄─── DSP 2025-1 ────►│ EDC control plane             │
 │  asset · policies · contract  │  catalog,           │  catalog request, EDR         │
 │  definition (= the offer)     │  negotiation,       │                               │
 │                               │  transfer           │                               │
 ├───────────────────────────────┤                     └───────────────┬───────────────┘
 │ EDC data plane  ◄─────────────┼──── GET data + EDR token ───────────┘
 │        │                      │
 │        ▼                      │       IssuerService issued the credentials,
 │ backend (submodel server)     │       BDRS maps BPN ↔ DID
 └───────────────────────────────┘
```

## The requests in one table

| Step | Actor → API | What it means |
|---|---|---|
| 00-Preflight | wallets | both companies hold the 4 Catena-X credentials |
| 01-Provide/01 | Bob → backend | the business data (a submodel) exists |
| 01-Provide/02–05 | Bob → his EDC | asset + access policy + usage policy + contract definition = **offer** |
| 02-Consume/01 | Alice → her EDC → Bob's EDC | **catalog**: Alice sees the offer (access policy passed) |
| 02-Consume/02 | Alice → her EDC → Bob's EDC | **negotiation**: contract agreed (usage policy passed), transfer starts |
| 02-Consume/03 | Alice → her EDC | wait for the **EDR** (endpoint + token) |
| 02-Consume/04 | Alice → her EDC | read the data plane address and token |
| 02-Consume/05 | Alice → **Bob's data plane** | **the data arrives** |
| 03-Refusals | Alice | unknown offer: nothing; no token: 401 |
| 04-Cleanup | Bob → his EDC | withdraw offer and policies (the asset stays, 409, because an agreement references it) |

## Words
- **EDC**: Eclipse Dataspace Connector, the company's "door" to the dataspace. The *control plane* negotiates, and the *data plane* moves data.
- **DSP**: Dataspace Protocol, how two connectors talk (catalog, negotiation, transfer).
- **DCP**: Decentralized Claims Protocol, how a connector proves its identity with credentials from its wallet.
- **BPN / DID**: business partner number (BPNL…) and decentralized identifier (`did:web:…`). DSP identifies participants by DID.
- **Access policy**: who may *see* an offer. **Usage policy**: what the partner must *agree to*.
- **EDR**: Endpoint Data Reference, the data plane URL plus a short-lived token.

Variables (`asset_id`, `offer_id`, `edr_token` …) are passed from request to request. See the *Vars* or the environment.
