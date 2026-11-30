# SentinelOne Response And RemoteOps

- Custom detection rules (STAR) and remote endpoint scripts (RemoteOps) are different tools with different blast radii.

## How it works

The study notes separate automated rule actions from hands-on remote scripting:

- **Storyline Active Response (STAR):** Pushes custom detection rules to a fleet or group and triggers an **alert** or **process kill** when activity matches.
- **Remote Script Orchestration / RemoteOps:** Runs scripts remotely across endpoints to collect forensic artifacts or perform cleanup actions.

Before running either, pin down four things: **which endpoints**, **what trigger**, **what data/action**, and **how you verify the result**.

## What can go wrong

- **Collapsing alert, kill, and script:** Treating STAR alerts, automated kills, and RemoteOps scripts as "the platform auto-remediates everything" hides very different operational risks.
- **Missing approval & syntax details:** The notes describe the features, not rule syntax, script examples, approval gates, or audit logs—confirm those in a real tenant before relying on them.

Evidence: Apple Notes (*Introduction to SentinelOne Technical Drivers*). Study notes only—no STAR rule, RemoteOps script, or fleet test was executed. Related: [SentinelOne detection context](/cabinet/security-platforms/sentinelone-detection-context/) and [Prompt Security browser controls](/cabinet/ai-security/prompt-security-browser-controls/).
