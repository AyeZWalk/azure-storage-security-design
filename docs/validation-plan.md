# Azure Blob Storage validation plan

This plan describes checks for a future lab. Use synthetic blobs and two test identities with separate read and write roles. Record the date, expected behavior, actual result, and any remediation for each check.

| Check | Pass condition | Evidence to keep |
| --- | --- | --- |
| Private path | An authorized workload on the intended private network can resolve the storage endpoint to a private IP and read a synthetic blob. | Redacted DNS output and a timestamped application log entry |
| Public path | The same authorized identity cannot read the blob from a host outside the approved network path. | Redacted response showing the request was denied |
| Anonymous access | An unauthenticated request from the private network cannot retrieve the blob. | Redacted denial response and the relevant account configuration |
| Role scope | The read-only identity can read the test blob. It cannot update or delete it. The writer can update it in the intended container. | Redacted role assignments and outcomes for each identity |
| Monitoring | A controlled configuration change produces an activity log entry and the configured alert. Blob access attempts appear in Blob diagnostic logs. | Timestamp, alert receipt, and a redacted log entry |
| Recovery | An operator can restore a previous version after a synthetic overwrite and recover a soft-deleted synthetic blob within the stated recovery window. | Before and after states and time to recover |

