# AI SIEM Ingestion And Integration Surfaces

- Getting logs into a SIEM, querying them during an investigation, and triggering an action in another tool are three separate integration paths.

## How it works

Trace any SIEM integration claim step by step from left to right:

```text
Source logs → Ingestion (OCSF / Kafka / Cribl) → Investigation (Purple AI / notebooks) → Outbound action (Splunk / ServiceNow / Okta)
```

- **Ingestion:** Native SentinelOne agent collection plus Kafka/Cribl connectors normalized into the **OCSF** schema.
- **Investigation:** Natural-language queries and saved notebooks via **Purple AI**.
- **Cross-tool actions:** Partner integrations named in the notes include **Splunk** (alerts/dashboards/remediation), **ServiceNow** (tickets), and **Okta** (identity triage/response).

## What can go wrong

- **Named connector ≠ mapped fields:** Listing Kafka, Cribl, or OCSF does not prove which fields actually map, what latency looks like, or whether retention fits your needs.
- **Summary ≠ verified action:** An AI investigation summary can be wrong, and an outbound integration (like Okta or ServiceNow) still needs proof that the action was authorized and completed.

Evidence: Apple Notes (*Singularity™ AI SIEM & Singularity…*, *Singularity Marketplace*, *Purple AI*). Study notes only—no connector config, OCSF event, or live integration was tested.
