# THIS ENTIRE WIKI STRUCTURE IS **WORK IN PROGRESS**

## Non-target Platform API

The Non-target Platform API is a REST API developed by Danmarks Miljøportal (DMP) for handling **non-target data** — raw analytical data files together with structured metadata and results describing non-target chemical analyses and cases.

The platform was developed through a series of workshops with participants from the Danish EPA (Miljøstyrelsen), the Danish Centre for Environment and Energy, the Geological Survey of Denmark and Energy (GEUS), and the University of Copenhagen (KU), building on learnings from the GANDALF & Aquaplexus projects.

### What can I do with this API?

- Create and manage non-target **cases**, and the **samples**, analytical **runs**, **processed data**, and **compound** results linked to them.
- Store and retrieve large raw data files (via Azure Blob Storage) alongside the structured metadata describing them.
- Use standardized code lists (**StanCode**) for selected fields, to keep metadata consistent across users and systems.
- Maintain full traceability from a case (root level) down to individual compound results (leaf level).

### Where do I start?

| I want to... | Go to |
|---|---|
| Understand how the system is built | [Solution Architecture](#wiki-page-solution-architecture) |
| Understand the data structure | [Data Model Overview](#wiki-page-data-model-overview) |
| Get access / authenticate | *Authentication & Access* — **[PLACEHOLDER]** |
| See example API calls | *Usage Examples* — **[PLACEHOLDER]** |

### Status

This documentation currently covers the solution architecture and data model. Authentication/authorization and concrete request/response examples are being added — see the placeholder pages linked above.