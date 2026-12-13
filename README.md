# Azure Disaster Recovery & Business Continuity (BCDR)

[![Azure Site Recovery](https://img.shields.io/badge/Azure_Site_Recovery-Cross--Region_DR-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![PowerShell](https://img.shields.io/badge/PowerShell-DR_Drills-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)

Enterprise BCDR automation featuring **Azure Backup**, **Recovery Services Vault**, **Azure Site Recovery (ASR)**, cross-region DR, **RTO/RPO planning**, PowerShell DR drill automation, failover/failback runbooks, and post-DR validation checklists.

## Cross-Region DR Flow

```mermaid
flowchart LR
    PRI["Primary Region (Production)"] -->|ASR Replication| SEC["Secondary Region (DR)"]
    PRI -->|Backup| RSV["Recovery Services Vault"]
    SEC -->|PowerShell DR Drill| VAL["Post-DR Validation"]
```
