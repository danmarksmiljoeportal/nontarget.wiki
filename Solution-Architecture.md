## Overview

The platform is a relatively simple architecture combining a REST API, a relational database for structured metadata, blob storage for large raw files, and an automated sync mechanism for standardized code lists.

**Components:**

| Component | Technology | Responsibility |
|---|---|---|
| REST API | Azure App Service | Exposes CRUD operations for the five core objects: Case, Sample, Run, ProcessedData, SampleCompound |
| Entity data | Azure PostgreSQL database | Stores structured metadata/entity data for all objects |
| Files | Azure Storage Account | Stores large raw data files referenced from `Run` objects |
| StanCode Sync | Azure Function | Synchronizes StanCode lists into the database, ensuring structured-list fields use approved, standardized values |

Files are uploaded through the API and downloaded through time-limited links directly from Blob Storage.