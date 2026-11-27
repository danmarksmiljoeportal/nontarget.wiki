## Purpose

Danmarks Miljøportal was asked to develop a simple solution for storing non-target data: large raw data files plus simple metadata and results.

## Prerequisites

- The API uses a **simple metadata model**. Essential metadata *not* described in the data model can be retrieved via the **StanLab API**.
- Access to the API is restricted through the **Danish Environmental Portal's user-management system**. (See [Authentication & Access](Authentication-&-Access))

## Functional requirements

The solution is built to support:

- Storage of all objects/entities in the defined data model.
- Storage of large data files via **Azure Blob Storage**.
- **CRUD operations** on all objects/entities via a REST API.
- CRUD operations on all relevant **structured lists** in the data model.
- **Traceability** throughout the data model, from root level (Case) to leaves/end-nodes (SampleCompound).
- Validation of selected input variables when working with the API.
- Integration to relevant **StanCode** lists for selected input variables.
- User-driven event-logging of relevant methods.