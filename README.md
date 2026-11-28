# Azure Blob Storage Security Design

**July 2026 · Network Security and Software · B.S. Cybersecurity**

I researched how to secure Azure Storage and completed coursework on cloud asset management and the Azure Well-Architected Framework. This case study applies that work to a proposed design for a fictional team that stores internal working documents and needs to recover files after accidental changes.

The coursework was a research and design exercise. The architecture and checks below are proposed for a future lab deployment.

## Design

```mermaid
flowchart TD
    app["Application in a private virtual network"] --> endpoint["Storage private endpoint"]
    endpoint --> storage["Azure Blob Storage"]
    storage --> monitor["Azure Monitor and Log Analytics"]
```

| Risk | Design decision | What I would check |
| --- | --- | --- |
| Anonymous access or public network exposure | Disallow anonymous blob access and disable public network access. Use a storage private endpoint and private DNS for the application subnet. | Confirm that the application resolves the service privately and that the public route rejects the request. |
| Access is broader than the workload needs | Authenticate the workload with a Microsoft Entra managed identity. Assign an Azure role at the narrowest practical scope. Disable Shared Key authorization after checking client compatibility. | Confirm that a reader can read only the intended data and cannot write to it. |
| Changes or deletes go unnoticed | Send Blob service diagnostic logs to Log Analytics. Alert on unexpected changes to networking or access settings. | Trigger a controlled change in the lab and check that the operator receives a useful notification. |
| A file is accidentally deleted or overwritten | Enable appropriate soft delete and versioning features. Set retention to the recovery window the team needs. | Restore a synthetic file and time the operation. |

## Trade-offs

A private endpoint limits the network paths the team needs to manage. It also means private DNS resolution and access from approved clients need their own verification. Versioning and soft delete add recovery options and can increase storage costs, so retention should be reviewed against the team's recovery needs and budget.

- [Verification plan](docs/validation-plan.md)
- [Microsoft Learn guide to securing an Azure Storage account](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage)
- [Azure Well-Architected guidance for Blob Storage](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-blob-storage)

