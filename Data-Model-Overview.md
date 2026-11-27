## Hierarchy

The data model is a strict one-to-many hierarchy from root to leaf:

```
Case  (root level — every non-target workflow starts with a case)
 └── Sample  (samples for the case)
      └── Run  (analytical examination of the sample; raw data files are attached here)
           └── ProcessedData  (data workflow and diagnostics for the run, incl. result DataVector)
                └── SampleCompound  (identified compound, concentration and certainty)
```

Each object has its own page in the sidebar. Fields marked with `*` on those pages are **mandatory**.

## Structured lists & StanCode

Several fields are backed by **structured lists** rather than free text, to keep values consistent across users:

- Fields marked *(Structured list)* are validated against either a curated local list, or a **StanCode** list (a national standard code list), synced automatically by the StanCode Sync function (see [Solution Architecture](Solution-Architecture)).
- Some structured-list fields have a **dependency** to another field — e.g. a given `SampleType` has a fixed set of valid `SampleTypeClass` values, and a given `Detector` has a fixed set of valid `DataAcquisitionMode` values. The API validates these dependencies.