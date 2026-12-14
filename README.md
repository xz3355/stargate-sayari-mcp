# Who Builds Stargate?

A short visual investigation into the companies and imported hardware behind OpenAI's first Stargate AI datacenter in Abilene, Texas, built with **Sayari MCP**.

**Live site:** https://xz3355.github.io/stargate-sayari-mcp/

Course: *Beyond the Brand: Harnessing Emerging Tech in Ethical Sourcing* (NYU Center for Global Affairs, Fall 2026), Session 4 assignment "Usage of Sayari MCP with your tooling."

## Question

Can we identify the Stargate datacenter's ownership, contractual relationships and suppliers using Sayari MCP, and where does the public record stop?

## Key findings

- **62** companies in Sayari are named "Stargate." The only plausible OpenAI match is a Delaware LLC formed on Jan. 22, 2025, the day after the announcement, with no owners or officers disclosed *(inferred)*.
- The campus is built through Crusoe-linked site companies (Abilene DC 1, Longhorn JV, WY DC 1–4) that share officers and an address *(registry)*.
- **102** U.S. import records into Crusoe: battery containers from CATL (China, on the Pentagon's Section 1260H list), Juniper routers via Flex (Malaysia), and bitcoin-mining rigs from Indonesia *(transaction)*.
- Second-tier component suppliers carry forced-labor and child-labor screening flags *(risk signals, not allegations)*.

## Sayari MCP tools used

| Step | Tool | Purpose |
|---|---|---|
| 1 | `search_entities` | Find "Stargate" companies and site entities |
| 2 | `get_entity_profile` | Officers, addresses, parent companies |
| 3 | `get_entity_summary` | Supplier identities and risk flags |
| 4 | `search_trade_facets` | Shipments to Crusoe by origin and product |
| 5 | `search_shipments` | Specific goods per supplier |
| 6 | `get_upstream_supply_chain` | Second-tier suppliers and risk flags |

Relationship types traced: **contractual** (leases, joint ventures from public reporting), **transactional** (customs records) and **inferred** (matching dates, addresses and officers).

## Files

- `index.html` — the single-page site (no build step).

Sources: Sayari Graph via Sayari MCP (Dec. 2026); ENR; DatacenterDynamics; RCR Wireless; U.S. DoD Section 1260H list.
