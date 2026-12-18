# NodeZero

NodeZero is an autonomous penetration testing platform that continuously identifies exploitable weaknesses across your infrastructure. By simulating real-world attack paths, NodeZero provides proof-based findings that help security teams prioritize remediation efforts.

This pack fetches NodeZero weakness series into Cortex as incidents for triage and remediation workflows. A weakness series is one weakness on one asset, tracked across every pentest that finds it, as shown in the NodeZero Remediation Hub.

## What Does This Pack Do?

- Creates one incident per weakness on an asset, regardless of how many pentests find it.
- Lets you choose which severities create incidents (CRITICAL and HIGH by default).
- Keeps each incident up to date with incoming mirroring (Cortex XSOAR only): last seen, pentest count, lifecycle status and severity. An incident whose weakness regresses is reopened, and one whose fix a 1-Click Verify pentest confirms is closed.
- Enriches each incident with actionable context: the proof NodeZero collected, downstream impacts and attack paths, context score, remediation guidance, CISA KEV and ransomware use, and a link to the weakness in NodeZero.
- Fetches weaknesses without a CVE too, identified by their NodeZero ID.
- Re-tests a weakness with a NodeZero 1-Click Verify pentest and reports whether the fix holds. The **NodeZero - 1-Click Verify** playbook records the result on the incident and closes it when the fix is confirmed.

## Upgrading From Version 1

Version 2 creates incidents from weakness series instead of from each pentest's weaknesses. Incidents created by version 1 are left as they are: they are not updated or closed. See the integration README for details.
