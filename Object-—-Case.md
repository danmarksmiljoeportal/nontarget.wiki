The root-level object containing information about a given non-target case. Any non-target workflow begins with a relevant case.

| Field | Datatype | Description | Requirement notes |
|---|---|---|---|
| `ID`* | Unique identifier | — | Auto generated |
| `Titel` | String (free text) | Title of the case | — |
| `Deescription` | String (free text) | *(description of the case — field name as documented, appears to contain a typo)* | — |
| `DataOwner`* | CVR/P-number/VAT number | — | CVR validation (nice to have) |
| `Remarks` | String (free text) | Additional text describing the given case | — |
| `Matrix`* | String (structured list) | — | StanCode list 1183 |
| `TimeStamp`* | TimeStamp | Case creation timestamp | Auto generated |
| `LastUpdated`* | TimeStamp | Last updated timestamp | Auto generated |