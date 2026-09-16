Metadata about the data workflow and diagnostics applied to a Run.

| Field | Datatype | Description | Requirement notes |
|---|---|---|---|
| `ID`* | Unique identifier | — | Auto generated |
| `DataProcessor`* | CVR/P-number/VAT number | The data processor | Manual input |
| `Method` | String (free text) | Method used to generate the analysis — e.g. Archetypal Analysis, NMF, feature detection; empty in case of QC/QA runs | **Mandatory if `DataVector` is non-empty** |
| `Legend` | String (free text) | Explanation of patterns; legend for stored variables, especially needed for e.g. archetypes | **Mandatory if `DataVector` is non-empty** |
| `Type`* | String (structured list) | Type of processed data | Should be maintained as a structured list. Draft values: `Targeted`, `Suspect Screening`, `Non-targeted`, `Pattern recognition` |
| `Note` | String (free text) | Additional text describing the processed data | — |
| `DataVector` | Float list (single precision) | The actual result data (not metadata) — can be a list of floats | Up to 1000 numbers; stored in separate files |