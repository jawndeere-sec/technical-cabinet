# Prompt Security: Browser Deployment And Controls

- A browser extension watches prompts typed into web AI tools—it is not an API gateway and does not cover desktop apps, IDEs, or backend API traffic.

## How it works

Think of this as a checkpoint right inside the browser tab before a prompt leaves the user's machine:

```text
MDM push (Jamf / JumpCloud / Intune) → Verify extension active → Pilot & observe AI traffic → Enforce PII redaction / block rules
```

According to the course notes, the rollout starts by checking OS/browser support, pushing the extension via MDM to a pilot group, and verifying the extension actually reports activity before turning on organization-wide rules. Once active, it can redact PII with placeholders, show user-education pop-ups, apply role-based rules, and block banned content.

## What can go wrong

- **Pushing MDM ≠ active protection:** A green MDM profile status does not prove the extension is enabled in the browser or seeing traffic.
- **Blind spots outside the browser:** A browser extension cannot inspect CLI tools, IDE copilots, or custom backend API calls.
- **Missing deployment details:** The study notes mention SaaS controls (like Notion or Salesforce) and redaction, but include no proxy config, fail-open/fail-closed behavior, or troubleshooting logs.

Evidence: Apple Notes (*Technical Deployment of Prompt Security*, *Demonstrating and Enforcing Security W/O Productivity Loss*, *Securing GenAI in Leading SaaS Apps*, *Accelerating the Prompt Security Pipeline*). Study notes only—no lab code or live deployment was tested. Related: [Retrieved content as untrusted input](/cabinet/ai-security/retrieved-content-trust-boundary/) and [SentinelOne response and RemoteOps](/cabinet/security-platforms/sentinelone-response-and-remoteops/).
