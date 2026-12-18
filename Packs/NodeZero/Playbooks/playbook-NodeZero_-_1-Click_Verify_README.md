Re-tests the weakness of a NodeZero Weakness incident with a NodeZero 1-Click Verify pentest, waits for the result, records it on the incident, and closes the incident when the pentest confirms the fix.

The NodeZero instance's API key must belong to a NodeZero user with the Org Admin or User role who has accepted the Terms & Conditions, and 1-Click Verify must be enabled on the NodeZero account. If the verify task fails because NodeZero refuses the key, see **Troubleshooting** in the NodeZero integration README, fix the cause, and rerun the task.

## Dependencies

This playbook uses the following sub-playbooks, integrations, and scripts.

### Sub-playbooks

This playbook does not use any sub-playbooks.

### Integrations

* NodeZero

### Scripts

* DeleteContext
* Print

### Commands

* closeInvestigation
* nodezero-weakness-series-verify
* setIncident

## Playbook Inputs

---

| **Name** | **Description** | **Default Value** | **Required** |
| --- | --- | --- | --- |
| FindingSeriesUuid | The finding_series_uuid of the weakness series to re-test. Defaults to the incident's mirror ID. | ${incident.dbotMirrorId} | Required |
| CloseIncident | Whether to close the incident when the pentest confirms the fix \(true or false\). | true | Optional |
| TimeoutSeconds | How long to wait for the result, in seconds. | 86400 | Optional |

## Playbook Outputs

---

| **Path** | **Description** | **Type** |
| --- | --- | --- |
| NodeZero.Verification.PentestId | The ID of the 1-Click Verify pentest. | string |
| NodeZero.Verification.Result | The result for the weakness series: Mitigated, FoundAgain, NotConfirmed or Pending. | string |
| NodeZero.Verification.PortalUrl | The link to the pentest in the Horizon3.ai Portal. | string |
