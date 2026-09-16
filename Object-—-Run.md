Examination of a sample using a specific analytic method.

| Field | Datatype | Description | Requirement notes |
|---|---|---|---|
| `ID`* | Unique identifier | — | Auto generated |
| `AnalysingLabCVR`* | CVR/P-number/VAT number | The analysing laboratory | Manual input |
| `MeasuringMethod`* | String (structured list) | Which analytic method is used | (Subset of) StanCode list 1010 — limited/curated version |
| `Detector`* | String (structured list) | Which detector was used for the run | Should be maintained as a structured list. Dependency: each `Detector` has a fixed array of valid `DataAcquisitionMode` values |
| `DataAcquisitionMode`* | String (structured list) | The way data was recorded | Should be maintained as a structured list. Dependent on `Detector` (see above) |
| `FractionationMethod`* | String (structured list) | How the sample was prepared | StanCode list 1026 |
| `Protocol`* | String (free text) | Additional text describing the given protocol | Must be filled in |
| `AcquisitionTime`* | TimeStamp | Time of acquisition | — |
| `DilutionFactor`* | Float | Level of dilution | Default value is 1. Must be strictly positive |
| `InstrumentCode` | String (free text) | Names and/or serial numbers, mainly for future reference | — |
| `FileReferences` | String/identifier | Reference to the relevant raw data files | No metadata about the files themselves is stored here — see [Solution Architecture](#wiki-page-solution-architecture) for how files are stored |