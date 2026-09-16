Compound concentration and certainty of identification.

| Field | Datatype | Description | Requirement notes |
|---|---|---|---|
| `ID`* | Unique identifier | — | Auto generated |
| `Name` | String (free text) | Name of the given compound | — |
| `SMILES`* | String (free text) | Simplified molecular-input line-entry system | No SMILES validation is performed |
| `LevelOfIDConfidence`* | Integer | Level of confidence in the compound identification | Always positive. Currently implemented as the **Schymanski Level**; may be expanded on later |
| `INChI`* | Unique identifier | — | Note: `INChI` is distinct from `INChIKey` |
| `AnalyticUncertainty` | Float (single) | Analytical uncertainty | — |
| `Concentration` | Float (double) | Concentration of the given compound | — |
| `Unit` | String (structured list) | Unit of concentration | StanCode list 1009. **Mandatory if `Concentration` is non-empty** |
| `DataVector` | Float list (single precision) | The actual result data (not metadata) — can be a list of floats | Up to 1000 numbers; stored in separate files |
| `Remarks` | String (free text) | — | — |