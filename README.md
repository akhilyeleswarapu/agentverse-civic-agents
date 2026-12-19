# Agentverse civic agents

Hosted Python uAgents for the Heard.SF civic intelligence prototype. This repository contains the Agentverse work only; the Firebase website and dashboard are maintained separately.

## Contents

- `agentverse_master.py`: conversational routing, source-grounded civic briefs, Claude through Runware, sf-visualizer integration, saved housing illustration, optional privacy and character-style extensions.
- `agentverse_agent_v1_1.py`: public legislative research and district context, official historical snapshots, live source attempts, and explicitly labeled fallbacks.

## Deploy on Agentverse

1. Create two separate hosted Python agents.
2. Paste the Council file into the Council agent editor and save/start it.
3. Paste the Master file into the Master agent editor.
4. Add `CITY_COUNCIL_AGENT_ADDRESS` to the Master's Agent Secrets using your Council address.
5. Add your Runware key as `RUNWARE_API_KEY` in Agent Secrets, then save/start the Master.
6. Chat with the Master's address in ASI:One. In an existing chat, select the Master as recipient or @mention its address.

Agentverse supplies the hosted `agent` object and startup lifecycle. These are hosted-agent sources, not standalone `python file.py` entrypoints. The code imports `uagents` and `uagents_core.contrib.protocols.chat`; hosted environments must provide compatible packages. No API credentials are included.

The Council can optionally use `ASI_ONE_API_KEY` for explicitly allowlisted callers configured through `AI_ALLOWED_SENDERS`; the Master uses Claude via Runware separately.

## Main demo

> Tell me about evictions in San Francisco and show me what stronger renter protections could change.

This opens a saved illustrative comparison of 100 modeled residents over five years, showing 5 displaced with modeled protections versus 10 without, with a chart and detail card. It does not execute a new simulation or predict actual evictions. The assumptions and evidence limits remain visible.

For public legislative evidence, use `browse`, then `the shelter one`. The historical shelter record is a separate example from the eviction illustration. Claude interpretation is labeled separately from the original evidence.

## Optional extensions

- `show me the safe transit demo`: PromptShield contact redaction and Memento Conversation Router role-denial example.
- `show me the safe housing demo`: PromptShield injection-blocking and Router denial example.
- `privacy demo`: Memento Data Minimizer fixed example with exact redaction verification.
- `grandma mode` / `normal voice`: optional Cocoa Critic written character style.

These use fixed demo fixtures and do not modify resident or civic records. The Router check is a role simulation, not production identity authentication. External agents must remain online and compatible.

## Connected agents

| Role | Address |
| --- | --- |
| Master deployment | `agent1qfmkl5n95cy57zxgvqt46g6k62hz5fnj6w8lv2aztyhq42ke76f3gyl02ks` |
| Council deployment | `agent1qtylnlfdtt47jns46uzd7adnl5p0jvsy67264w4clzmxggdm74yz7dkxqjq` |
| sf-visualizer | `agent1qwvyy424jtek9thzch6x4neqgd9wh5rvjhve9uefzdg6lnz09se9vqv0ass` |
| PromptShield | `agent1qdjzk2wf4e73dp8m89mkdc5ptal20l79hr5vwv0xh6yscjfx3a6574afgzr` |
| Memento Conversation Router | `agent1qflna768j73vlkqmenva62n9297q5a2npwe345erjvqggx5zccwfzmhznwp` |
| Memento Data Minimizer | `agent1qg0gh2vj43xagsc2ay7eaelt26hmrs5dz3rmu2er9p9jyw2u0apekmw0y4g` |
| Cocoa Critic | `agent1qfp4y0304w85fmcf7mfehfsh2khk4v98sf5kxfzjqvwztmfzzufxchzg5xh` |

Only the Master and Council source files are included. The visualizer and acquired extensions are independently hosted integrations; their implementations are not copied here. The proposed Civic Futures / Free Agent has not been implemented or deployed.

## Evidence and reliability

Council sources include SF Legistar, DataSF district information, official Board of Supervisors records, and official adjusted 2020 Census counts on 2022 district boundaries. A secondary discovery index is treated as requiring verification. Historical snapshots are not current-status claims. Requests use bounded timeouts and public-data caches. Model-provider failure preserves the source-grounded response.

Live browser checks on December 18, 2026 covered the natural housing prompt, chart and cards, Claude explanation through Runware, and the two optional safety examples. Python sources were syntax-checked before export. A deprecated Claude temperature parameter was removed after the provider rejected it. Deployment configuration and external-agent availability can change.

Team: Rudraksh Jadhav, Shubham Sahakari, Akhil Yeleswarapu.
