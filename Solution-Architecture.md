## Overview

The platform is a relatively simple architecture combining a REST API, a relational database for structured metadata, blob storage for large raw files, and an automated sync mechanism for standardized code lists.

**Components:**

| Component | Technology | Responsibility |
|---|---|---|
| REST API | Azure App Service | Exposes CRUD operations for the five core objects: Case, Sample, Run, ProcessedData, SampleCompound |
| Entity data | Azure PostgreSQL database | Stores structured metadata/entity data for all objects |
| Files | Azure Storage Account | Stores large raw data files referenced from `Run` objects |
| StanCode Sync | Azure Function | Synchronizes StanCode lists into the database, ensuring structured-list fields use approved, standardized values |

## How it fits together

1. Clients call the REST API to create/read/update/delete Case, Sample, Run, ProcessedData, and SampleCompound records.
2. Structured/entity data is persisted in the PostgreSQL database.
3. Large raw data files (referenced by `Run.FileReferences`) are stored separately in Azure Blob Storage — metadata about the files themselves is *not* stored.
4. An Azure Function periodically syncs relevant **StanCode** lists into the database, so that structured-list fields across the data model stay aligned with the shared national code lists.