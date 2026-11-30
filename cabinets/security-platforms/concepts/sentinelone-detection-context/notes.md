# SentinelOne Detection Context

- Spotting a suspicious file, linking events into a story, and hunting across raw logs are three different jobs.

## How it works

The SentinelOne notes split endpoint visibility into three layers:

```text
Static / Behavioral Engine (alert) → Storyline (links events by ID) → Deep Visibility (query raw telemetry)
```

- **File & behavioral detection:** Flags bad files or suspicious process behavior on the endpoint.
- **Storyline:** Ties related process, file, and network events together under one ID so an analyst doesn't have to stitch isolated alerts together by hand.
- **Deep Visibility:** The search surface for querying underlying endpoint events to test a hypothesis.

## What can go wrong

- **Alert ≠ full story:** An endpoint verdict tells you *something* fired; it doesn't prove intent or show the whole blast radius without checking the linked events.
- **Course summary ≠ tested telemetry:** These notes contain no event schema, sample trace, or head-to-head EDR benchmark—verify against real logs before assuming coverage.

Evidence: Apple Notes (*Introduction to SentinelOne Technical Drivers*, *S1 Singularity Endpoint*). Study notes only—no lab code, sample trace, or live SentinelOne deployment was tested. Related: [SentinelOne response and RemoteOps](/cabinet/security-platforms/sentinelone-response-and-remoteops/).
