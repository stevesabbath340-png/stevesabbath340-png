![Matthew Winston Williams — Cloud Security and Microsoft Azure](./profile-banner.png)

I'm Matthew, a cybersecurity student in South Africa and a Microsoft Certified Azure Administrator Associate. I build Azure labs to answer practical questions. If someone deletes every file in a storage container, how quickly can I recover the data and prove it hasn't changed?

## [Project PHOENIX · Azure Blob Storage disaster recovery](https://github.com/stevesabbath340-png/azure-phoenix-disaster-recovery)

I simulated a corrupted CSV and a mass deletion at a fictional financial services firm. I used KQL to trace 20 deletions to a single identity, then restored **20 files containing 1,000 synthetic client records** from a protected archive. All 20 SHA-256 checksums matched the originals.

The recovery script took **20 seconds**. The full drill took **12 minutes and 5 seconds** from the first deletion to verified recovery. Most of that time passed before I started the script, so my next experiment is to measure how quickly a scheduled alert could reach an operator.

[See the evidence](https://github.com/stevesabbath340-png/azure-phoenix-disaster-recovery/blob/main/evidence/README.md) · [Explore the KQL queries](https://github.com/stevesabbath340-png/azure-phoenix-disaster-recovery/tree/main/queries) · [Try the Python integrity check](https://github.com/stevesabbath340-png/azure-phoenix-disaster-recovery#try-the-integrity-check-locally)

## What I'm learning

I'm studying Azure architecture for AZ-305. I'm especially interested in designing backups that remain accessible if the primary storage account becomes unavailable.

**Tools I use** · Microsoft Entra ID, Azure CLI, Log Analytics, KQL, Bash and Python

[Connect with me on LinkedIn](https://www.linkedin.com/in/matthew-williams-1b7831375/)
