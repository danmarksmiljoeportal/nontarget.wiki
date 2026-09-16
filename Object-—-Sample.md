Samples belonging to a given non-target case.

| Field | Datatype | Description | Requirement notes |
|---|---|---|---|
| `ID`* | Unique identifier | — | Auto generated |
| `SampleOriginID` | Unique identifier | Reference to the ID of the given sample. Required to retrieve additional metadata via the StanLab API | — |
| `SampleOriginSystem` | String (structured list) | The relevant system from which the sample originates, if any. Required to retrieve additional metadata via the StanLab API | Should be maintained as a structured list; method for retrieval exists via StanLab API |
| `Remarks` | String (free text) | Additional text describing the given sample | — |
| `SampleType`* | String (structured list) | Information about the sample type — e.g. QC's, blanks, etc. | Should be maintained as a structured list. Dependency: each `SampleType` has a fixed array of valid `SampleTypeClass` values |
| `SampleTypeClass`* | String (structured list) | The actual class of the given type | Should be maintained as a structured list. Dependent on `SampleType` (see above) |