## Hierarchy

The data model is a strict one-to-many hierarchy from root to leaf:

```
Case  (root level — a given non-target case)
 └── Sample  (one or more samples for the case)
      └── Run  (one or more analytical runs/examinations of the sample)
           └── ProcessedData  (metadata about data workflows and diagnostics for the run)
                └── SampleCompound  (compound concentration and certainty, resulting from processed data)
```

- **Case** is the root-level object; any non-target workflow begins with a case.
- **Sample**: samples belonging to a case.
- **Run**: an examination of a sample using a specific analytic method. Each Run holds references to one-to-many large raw data files (stored in Blob Storage, not as metadata).
- **ProcessedData**: metadata describing the data workflow/diagnostics applied to a Run, including the actual (non-metadata) result data as a `DataVector`.
- **SampleCompound**: the identified compound(s), their concentration, and certainty of identification.

Fields marked with `*` in the tables below are **mandatory**.

## Object reference pages

- [Object: Case](#wiki-page-object-case)
- [Object: Sample](#wiki-page-object-sample)
- [Object: Run](#wiki-page-object-run)
- [Object: ProcessedData](#wiki-page-object-processeddata)
- [Object: SampleCompound](#wiki-page-object-samplecompound)

## Structured lists & StanCode

Several fields are backed by **structured lists** rather than free text, to keep values consistent across users:

- Fields marked *(Structured list)* below are validated against either a curated local list, or a **StanCode** list (a national standard code list), synced automatically via the StanCode Sync function (see [Solution Architecture](#wiki-page-solution-architecture)).
- Some structured-list fields have a **dependency** to another field — e.g. a given `SampleType` has a fixed set of valid `SampleTypeClass` values, and a given `Detector` has a fixed set of valid `DataAcquisitionMode` values. The API validates these dependencies.