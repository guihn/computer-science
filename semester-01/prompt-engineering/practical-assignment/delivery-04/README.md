<table width="100%">
<tr>
<td align="left" width="5000"><strong>English</strong> | <a href="LEIAME.md">Português</a></td>
<td align="right" width="5000"><a href="../../../../">Index</a> | <a href="../">Parent folder</a></td>
</tr>
</table>

# Delivery 04 · ValidaMarket

## Description

ValidaMarket supports expiration monitoring in supermarkets. A lot description provides product, batch identifier, complete expiration date, quantity, section and storage conditions. Six Gemini prompts extract data, classify expiration risk, propose an action and generate a local alert. Field review and action approval provide human control between the model calls.

## Assignment summary

The fourth practical delivery requires a functional prototype with an LLM call at runtime, source code on GitHub and recorded tests. The implemented scope follows expiration control from the preceding practical delivery. F01–F08 cover lot review, extraction, classification, recommendation, approval and alerts, history, weekly loss reporting and customer service. CSV import and external message delivery remain outside the implemented scope.

See [ValidaMarket](../../../../projects/valida-market/) for the source code, prompts, setup instructions and tests.
