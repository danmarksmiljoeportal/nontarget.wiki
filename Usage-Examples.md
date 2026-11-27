This page walks through a simple, complete example:

1. [Get access](#1-get-access)
2. [Look up structured-list values](#2-look-up-structured-list-values)
3. [Create three levels: Case → Sample → Run](#3-create-three-levels-case--sample--run)
4. [Upload a file to the run](#4-upload-a-file-to-the-run)
5. [Create ProcessedData and SampleCompound](#5-create-processeddata-and-samplecompound)
6. [Read from the API and download a file](#6-read-from-the-api-and-download-a-file)

The examples use `curl` and `jq` in a bash shell against the **test** environment, but any HTTP client works. Every call can also be tried in [Swagger](https://non-target.test.miljoeportal.dk/api/swagger).

## 1. Get access

Request Client Credentials with **both** the Data Owner and the Data Contributor role, as described in [Authentication & Access](Authentication-&-Access). Then fetch a token:

```bash
API="https://non-target.test.miljoeportal.dk/api"   # prod: https://non-target.miljoeportal.dk/api
IDP="https://log-in.test.miljoeportal.dk"            # prod: https://log-in.miljoeportal.dk

TOKEN=$(curl -s -X POST "$IDP/runtime/oauth2/token.idp" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=$CLIENT_ID" \
  -d "client_secret=$CLIENT_SECRET" | jq -r .access_token)

AUTH="Authorization: Bearer $TOKEN"
```

Check that the token contains your CVR in the `vat` claim and the roles you need in the `role` claim(s). See [Verify your token](Authentication-&-Access#verify-your-token).

## 2. Look up structured-list values

Several fields must contain a value from a structured list (master data). There are two kinds:

| Kind | Sent as | Fields |
|---|---|---|
| **StanCode** list | the StanCode number (`scCode`) | `matrixSc` (list 1183), `measuringMethodSc` (list 1010), `fractionationMethodSc` (list 1026), `unitSc` (list 1009) |
| **Local** list | the master-data `id` (GUID) | `sampleTypeId`, `sampleTypeClassId`, `sampleOriginSystemId`, `detectorId`, `dataAcquisitionModeId`, `typeId` (processed data) |

List the available types, and query values per type. These lookup endpoints do not need a token.

```bash
curl -s "$API/master-data/types" | jq
# ["SampleType","SampleTypeClass","OriginSystem","DataAcquisitionMode","Detector",
#  "ProcessedDataType","Matrix","FractionationMethod","MeasuringMethod","Unit"]

# StanCode lists: use scCode
curl -s "$API/master-data?type=Matrix"              | jq '.[] | {name, scCode, active}'
curl -s "$API/master-data?type=MeasuringMethod"     | jq '.[] | {name, scCode, active}'
curl -s "$API/master-data?type=FractionationMethod" | jq '.[] | {name, scCode, active}'
curl -s "$API/master-data?type=Unit"                | jq '.[] | {name, scCode, active}'

# Local lists: use id. The parent lists show their valid children in "subData"
curl -s "$API/master-data?type=SampleType"        | jq '.[] | {id, name, subData}'
curl -s "$API/master-data?type=Detector"          | jq '.[] | {id, name, subData}'
curl -s "$API/master-data?type=ProcessedDataType" | jq '.[] | {id, name, active}'
```

To look up a single StanCode value, filter on list and code, e.g. `GET /master-data?scList=1183&scCode=<code>`.

The `sampleTypeClassId` must be one of the `subData` entries of the chosen `SampleType`, and the `dataAcquisitionModeId` must be one of the `subData` entries of the chosen `Detector`. Only use values where `active` is `true`.

For the rest of the example, put the values you picked into variables:

```bash
MATRIX_SC=<scCode from Matrix>
SAMPLE_TYPE_ID=<id from SampleType>
SAMPLE_TYPE_CLASS_ID=<id from that SampleType's subData>
MEASURING_METHOD_SC=<scCode from MeasuringMethod>
FRACTIONATION_METHOD_SC=<scCode from FractionationMethod>
DETECTOR_ID=<id from Detector>
DATA_ACQUISITION_MODE_ID=<id from that Detector's subData>
PROCESSED_DATA_TYPE_ID=<id from ProcessedDataType>
UNIT_SC=<scCode from Unit>
MY_CVR=DK12345678
```

## 3. Create three levels: Case → Sample → Run

Every create call returns the `id` (GUID) of the new object as a JSON string. That id is used as parent on the next level.

### Case (requires Data Owner)

The case owner is set automatically from the CVR in your token. To be allowed to add samples to the case, your CVR must also be listed in `dataContributors`.

```bash
CASE_ID=$(curl -s -X POST "$API/cases" -H "$AUTH" -H "Content-Type: application/json" -d '{
  "title": "Example case",
  "description": "Screening of surface water, spring 2026",
  "matrixSc": '"$MATRIX_SC"',
  "remarks": "Created from the wiki example",
  "dataContributors": ["'"$MY_CVR"'"],
  "public": false
}' | jq -r .)

echo "Case: $CASE_ID"
```

| Field | Required | Note |
|---|---|---|
| `public` | Yes | `true` makes the case and everything below it readable by everyone, also without a token. |
| `matrixSc` | Yes | StanCode list 1183 |
| `title` | No | Max 256 characters |
| `description` | No | Max 8000 characters |
| `dataContributors` | No | CVR numbers in the format `DK` + 8 digits. Can also be added later with `POST /cases/{id}/contributors`. |

### Sample (requires Data Contributor)

```bash
SAMPLE_ID=$(curl -s -X POST "$API/samples" -H "$AUTH" -H "Content-Type: application/json" -d '{
  "caseId": "'"$CASE_ID"'",
  "sampleTypeId": "'"$SAMPLE_TYPE_ID"'",
  "sampleTypeClassId": "'"$SAMPLE_TYPE_CLASS_ID"'",
  "remarks": "Sample 1"
}' | jq -r .)

echo "Sample: $SAMPLE_ID"
```

`sampleOriginId` and `sampleOriginSystemId` are optional, and are used to look up more metadata in the StanLab API.

### Run (requires Data Contributor)

```bash
RUN_ID=$(curl -s -X POST "$API/runs" -H "$AUTH" -H "Content-Type: application/json" -d '{
  "sampleId": "'"$SAMPLE_ID"'",
  "analysingLabCvr": "'"$MY_CVR"'",
  "measuringMethodSc": '"$MEASURING_METHOD_SC"',
  "fractionationMethodSc": '"$FRACTIONATION_METHOD_SC"',
  "detectorId": "'"$DETECTOR_ID"'",
  "dataAcquisitionModeId": "'"$DATA_ACQUISITION_MODE_ID"'",
  "protocol": "SPE, 500 mL, eluted with methanol",
  "acquisitionTime": "2026-04-15T10:30:00+02:00",
  "dilutionFactor": 1,
  "instrumentCode": "Orbitrap Exploris 240, SN 1234"
}' | jq -r .)

echo "Run: $RUN_ID"
```

All fields except `instrumentCode` are required. `dilutionFactor` must be greater than 0.

## 4. Upload a file to the run

Raw data files are attached to a run. Send the file as `multipart/form-data` in a field named `file`:

```bash
FILE_ID=$(curl -s -X POST "$API/runs/$RUN_ID/files" -H "$AUTH" \
  -F "file=@./sample1_run1.mzML" | jq -r .)

echo "File: $FILE_ID"
```

- Upload one file per request. Repeat the call to attach more files.
- Limits: max **1 GB** per file and max **10 files** per run.
- Delete a file with `DELETE /files/{fileId}`.

## 5. Create ProcessedData and SampleCompound

Both require the Data Contributor role, like Sample and Run.

### ProcessedData

ProcessedData belongs to a run:

```bash
PROCESSED_DATA_ID=$(curl -s -X POST "$API/processed-data" -H "$AUTH" -H "Content-Type: application/json" -d '{
  "runId": "'"$RUN_ID"'",
  "dataProcessor": "'"$MY_CVR"'",
  "typeId": "'"$PROCESSED_DATA_TYPE_ID"'",
  "method": "Feature detection",
  "legend": "Intensity per detected feature",
  "dataVector": [0.12, 0.56, 1.03, 0.87],
  "note": "Processed with in-house workflow v2"
}' | jq -r .)

echo "ProcessedData: $PROCESSED_DATA_ID"
```

| Field | Required | Note |
|---|---|---|
| `runId` | Yes | The parent run |
| `dataProcessor` | Yes | CVR in the format `DK` + 8 digits |
| `typeId` | Yes | Id from the `ProcessedDataType` list |
| `dataVector` | No | List of numbers, max 1000 items |
| `method`, `legend` | When `dataVector` is set | Leave out for QC/QA runs without a data vector |
| `note` | No | Free text |

### SampleCompound

SampleCompound belongs to a processed data:

```bash
SAMPLE_COMPOUND_ID=$(curl -s -X POST "$API/sample-compounds" -H "$AUTH" -H "Content-Type: application/json" -d '{
  "processedDataId": "'"$PROCESSED_DATA_ID"'",
  "name": "Caffeine",
  "smiles": "CN1C=NC2=C1C(=O)N(C(=O)N2C)C",
  "levelOfIdConfidence": 2,
  "inChl": "<GUID>",
  "analyticUncertainty": 0.05,
  "concentration": 12.5,
  "unitSc": '"$UNIT_SC"',
  "dataVector": [0.4, 0.9],
  "remarks": "Confirmed against reference standard"
}' | jq -r .)

echo "SampleCompound: $SAMPLE_COMPOUND_ID"
```

| Field | Required | Note |
|---|---|---|
| `processedDataId` | Yes | The parent processed data |
| `smiles` | Yes | Not validated |
| `levelOfIdConfidence` | Yes | Schymanski level, greater than 0 |
| `inChl` | Yes | Sent as a GUID |
| `unitSc` | Yes | StanCode list 1009 |
| `concentration` | No | |
| `name`, `analyticUncertainty`, `dataVector`, `remarks` | No | `dataVector` max 1000 items |

## 6. Read from the API and download a file

### List cases

```bash
curl -s "$API/cases?page=0&pageSize=20" -H "$AUTH" | jq
```

Returns `{ "total": <n>, "items": [ ... ] }` with the cases you can read (see [User Management](User-Management-(Overview))). Filter on owner with `?dataOwner=DK12345678`.

### Walk down the hierarchy

```bash
curl -s "$API/cases/$CASE_ID"          -H "$AUTH" | jq   # the case
curl -s "$API/cases/$CASE_ID/samples"  -H "$AUTH" | jq   # samples in the case
curl -s "$API/samples/$SAMPLE_ID/runs" -H "$AUTH" | jq   # runs of the sample
curl -s "$API/runs/$RUN_ID"            -H "$AUTH" | jq   # the run, including its files
curl -s "$API/runs/$RUN_ID/files"      -H "$AUTH" | jq   # files of the run
curl -s "$API/runs/$RUN_ID/processed-data" -H "$AUTH" | jq                       # processed data of the run
curl -s "$API/processed-data/$PROCESSED_DATA_ID/sample-compounds" -H "$AUTH" | jq # compounds of the processed data
```

### Download a file

`GET /files/{fileId}` returns a time-limited download link (Azure Blob Storage SAS URL), valid for 30 minutes:

```bash
URL=$(curl -s "$API/files/$FILE_ID" -H "$AUTH" | jq -r .)
curl -s -o downloaded.mzML "$URL"
```

The download link itself needs no token, so do not share it beyond its intended use.

## Clean up

Deleting a case removes everything below it, including uploaded files:

```bash
curl -s -X DELETE "$API/cases/$CASE_ID" -H "$AUTH"
```
