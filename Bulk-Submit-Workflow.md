## Bulk Submit Workflow

Note: The Bulk Submit workflow is a work in progress and may change as the specification evolves and is tested further.


***


The following Wiki page details how the `deqm-test-server` can be used as a Data Recipient/Consumer in a Bulk Submit workflow with [`bulk-export-server`](https://github.com/projecttacoma/bulk-export-server) as the Data Provider. This page also details how [`synthea`](https://github.com/synthetichealth/synthea) can be used in this workflow to generate larger amounts of patient data for testing purposes. The Bulk Submit workflow is detailed by the [Bulk Data Access IG v4.0.0](https://build.fhir.org/ig/HL7/bulk-data/en/submit.html).

### Synthea Patient Upload for Bulk Submit Workflow

For true bulk testing of the Bulk Submit workflow, large amounts of FHIR Patient data can be generated using [synthea](https://github.com/synthetichealth/synthea). Follow the instructions in the [README.md](https://github.com/synthetichealth/synthea?tab=readme-ov-file#developer-quick-start) for running synthea.

Once you have synthea patients generated, either in the `synthea/output/fhir` directory or in another directory, you can easily upload them to the `bulk-export-server` by doing the following:

1. Start the `bulk-export-server` with `npm run start`
2. Run `npm run post-synthea-patients <path to synthea patients directory>`

Those patients and their data will now be available for `$export` on the `bulk-export-server` and therefore available for `$bulk-submit` in the `deqm-test-server`.

### Bulk Export

The [Draft Bulk Submit IG's section on Bulk Submit's Relationship to Bulk Export](https://hackmd.io/@argonaut/rJoqHZrPle#Relationship-to-Bulk-Export) lists different ways the Bulk Submit operation can be used. The workflow between `deqm-test-server` and `bulk-export-server` currently has two approaches implemented:

1. Standalone context with pre-generated FHIR data set.
2. Triggered directly by the Bulk Export Server WITHOUT the export being initiated by the data recipient. (This corresponds to the expected future-facing Bulk Export kickoff request.)

#### Pre-generated FHIR Data Set

The `$bulk-submit` operation has a FHIR Parameter resource request body that SHALL include a `manifestUrl` attribute (MAY be omitted when the operation is being called to set the `submissionStatus` to `complete` or `aborted`). The `manifestUrl` is a url pointing to a Bulk Export Manifest with a pre-coordinated FHIR data set. The `bulk-export-server` `$export` operation creates this `manifestUrl` in the `$export` workflow:

1. Make sure the `bulk-export-server` `.env` file has `BULK_BASE_URL = http://localhost:3001` and `PORT = 3001`. Start the server by running `npm run start`.
2. Kickoff a `$export` request by sending a POST (or GET) request to the following (varying export parameters may be used as desired):

`POST http://localhost:3001/$export`

3. Copy the `Content-Location` in the response header (will be of format `http://localhost:3001/bulkstatus/<id>`). This endpoint is this $export's `manifestUrl`.

4. Send a GET request to the copied Content-Location:

`GET https://localhost:3001/bulkstatus/<id>`

#### Bulk Export Server Bulk Submit Kickoff
The Bulk Export Server Bulk Submit Kickoff can be initialized using either a normal $export request which includes a `bulkSubmitEndpoint` parameter or by sending a request to `[fhir base]/bulkstatus/[client id]/kickoff-import`. See the [Bulk Submit Kickoff By Bulk Export Server](https://github.com/projecttacoma/deqm-test-server/wiki/Bulk-Submit-Workflow#bulk-submit-kickoff-by-bulk-export-server) section for more information.

### Bulk Submit

#### Bulk Submit Operation

The `deqm-test-server` supports the [`$bulk-submit` Operation](https://build.fhir.org/ig/HL7/bulk-data/en/submit.html#request-data-consumer-endpoint) endpoint and acts as the Data Recipient in the Bulk Submit workflow.

##### Request

`POST http://localhost:3000/4_0_1/$bulk-submit`

##### Parameters

The request body must be a valid FHIR Parameters resource with the following required parameters:

- `submitter`
- `submissionId`

Supported Optional Parameters:

- `fhirBaseUrl` (SHALL be populated when `manifestUrl` is populated)
- `manifestUrl` (MAY be omitted when the operation is called to set the submissionStatus to `complete` or `aborted`)
- `submissionStatus` (default status when not provided is `in-progress`)
- `replacesManifestUrl`

Optional Parameters NOT Yet Supported:

- `outputFormat`
- `fileRequestHeader`
- `oauthMetadataUrl`
- `fileEncryptionKey`
- `metadata`
- `import`

##### Workflow

1. Start `deqm-test-server` by running `npm run start`.
2. Kickoff a `$bulk-submit` request by sending a POST request to the following:

`POST http://localhost:3000/4_0_1/$bulk-submit`

Make sure the request body is a valid FHIR Parameters resource with required parameters and any optional parameters as long as they are currently supported by the server. Example:

```json
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "manifestUrl",
      "valueString": "http://localhost:3001/bulkstatus/73845bf7-6908-4bc0-bba3-b1544992bf33"
    },
    {
      "name": "submitter",
      "valueIdentifier": {
        "value": "ExampleSubmitterValue"
      }
    },
    {
      "name": "submissionId",
      "valueString": "Submission"
    },
    {
      "name": "FHIRBaseUrl",
      "valueUrl": "http://localhost:3001"
    },
    {
      "name": "submissionStatus",
      "valueCoding": {
        "system": "http://hl7.org/fhir/uv/bulkdata/ValueSet/submission-status",
        "code": "in-progress"
      }
    },
    {
      "name": "replacesManifestUrl",
      "valueUrl": "http://localhost:3001/bulkstatus/849d1e04-ce2c-49c6-a176-73ec7f6c5805"
    }
  ]
}
```

#### Bulk Submit Status Operation

The `deqm-test-server` supports the [`$bulk-submit-status` Operation](https://build.fhir.org/ig/HL7/bulk-data/en/submit.html#kick-off-request) endpoint.

##### Request

`POST http://localhost:3000/4_0_1/$bulk-submit-status`

##### Parameters

The request body must be a valid FHIR Parameters resource with the following required parameters:

- `submitter`
- `submissionId`

Optional Parameters NOT Yet Supported:

- `_outputFormat`

##### Workflow

1. Once a `$bulk-submit` request is sent, updates on the status of the submission can be retrieved by requesting a status endpoint with a `$bulk-submit-status` operation.

2. Send a `$bulk-submit-status` request by sending a POST request to the following:

`POST http://localhost:3000/4_0_1/$bulk-submit-status`

Make sure the request body is a valid FHIR Parameters resource with required parameters and any optional parameters as long as they are currently supported by the server. Example:

```json
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "submitter",
      "valueIdentifier": {
        "value": "ExampleSubmitterValue"
      }
    },
    {
      "name": "submissionId",
      "valueString": "Submission"
    }
  ]
}
```

3. The `Content-Location` header of the response body will contain the absolute URL of an endpoint for subsequent status requests (polling location).

#### Bulk Data Status Polling Request

The `deqm-test-server` supports the Bulk Data Status Polling Request that follows the FHIR Asynchronous Request Pattern. The [Bulk Access IG's Bulk Data Status Polling Request Section](https://build.fhir.org/ig/HL7/bulk-data/en/submit.html#bulk-data-status-request) describes what the Data Recipient returns when the submission is incomplete or still in progress and when the submission is complete, with or without errors.

The `deqm-test-server` returns a HTTP status of `202 Accepted` when the submission is incomplete or still being processed, but does NOT currently return a partial export manifest in the response body (IG MAY requirement).

The `deqm-test-server` returns a HTTP status of `200 OK` when the submission is complete. Details regarding what is returned in the export manifest by the Data Recipient at the completion of the submission appears to be left up to the implementer in the IG. Currently, the `deqm-test-server` returns an export manifest with the following required parameters:

- `extension` - `submissionId` element
- `transactionTime`
- `request`
- `requiresAccessToken`
- `output`
- `error`

The server currently includes both `output` and `error` array parameters in the export manifest, with the intention that, as described by the IG, "the Data Recipient MAY return a manifest with empty output and error sections if there isn't relevant information to communicate and the submission is complete".

###### output.ndjson

The IG is not entirely clear on what to return in the case where there are no errors encountered in the submission, so the server currently populates the export manifest `output` array with an object that includes the following attributes:

- `extension` with an element `manifestUrl` that is the manifestUrl from the Data Provider
- `url` that is the url of the `output.ndjson` file containing Operation Outcomes

Example:

```json
	"output": [
		{
			"extension": {
				"manifestUrl": "http://localhost:3001/bulkstatus/73845bf7-6908-4bc0-bba3-b1544992bf33"
			},
			"url": "http://localhost:3000/4_0_1/file/ExampleSubmitterValue-Submission/output.ndjson"
		}
	]
```

The `output.ndjson` file contains informational FHIR OperationOutcome resources for each ndjson file from the original Import Manifest `output`. Each OperationOutcome includes a `valueRelatedArtifact` extension at its root that references the ndjson resources that the OperationOutcome is related to. Additionally, while not described in the Draft Bulk Submit IG, our server implementation includes the number of rows processed in each ndjson informational OperationOutcome in `output.ndjson`.

Example:

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "information",
      "code": "informational",
      "details": {
        "text": "Successfully processed 41 rows."
      }
    }
  ],
  "extension": [
    {
      "url": "http://hl7.org/fhir/StructureDefinition/artifact-relatedArtifact",
      "valueRelatedArtifact": {
        "type": "documentation",
        "url": "http://localhost:3001/71cde33b-e864-4813-8917-4d3d0fdae2de/Condition.ndjson"
      }
    }
  ]
}
```

###### errors.ndjson

The IG contains more guidance when errors are encountered during submission. When these errors are encountered, the server populates the export manifest `error` section array with an object that includes the following attributes:

- `extension` with an element `manifestUrl` that is the manifestUrl from the Data Provider
- `url` that is the url of the `errors.ndjson` file containing Operation Outcomes

NOTE: The IG describes that item in the error section may contain a `countSeverity` extension. This server currently does NOT support this extension.

Example:

```json
  "error" : [
    {
      "extension": {
        "manifestUrl": "https://example.com/manifests/3556d214-c6e2-42e6-a7f7-89690f7a40bb_2"
    },
    "url": "https://example.com/output/validation_errors_2.ndjson"
    }
  ]
```

The `errors.ndjson` file contains FHIR OperationOutcome resources for each ndjson file from the original Import Manifest `output`. Like the Operation Outcomes in `output.ndjson` in the success case, each OperationOutcome includes a `valueRelatedArtifact` extension at its root that references the ndjson resources that the OperationOutcome is related to.

Example:

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "error",
      "code": "processing",
      "details": {
        "text": "ndjson retrieval of http://localhost:3001/d1cbe100-e9b5-43f0-b27d-3ec5e60bbf20/afdsClaim.ndjson failed with message: Request failed with status code 404"
      }
    }
  ],
  "extension": [
    {
      "url": "http://hl7.org/fhir/StructureDefinition/artifact-relatedArtifact",
      "valueRelatedArtifact": {
        "type": "documentation",
        "url": "http://localhost:3001/d1cbe100-e9b5-43f0-b27d-3ec5e60bbf20/afdsClaim.ndjson"
      }
    }
  ]
}
```

#### Bulk Submit Kickoff By Bulk Export Server

The other Bulk Submit Workflow that the server has implemented in the [bulk-export-server](`https://github.com/projecttacoma/bulk-export-server`) is the ability for the `$export` operation to kickoff a `$bulk-submit` operation in `deqm-test-server` when the export is complete. The server currently has two ways to do this: sending `bulkSubmitEndpoint` and `bulkSubmitStatusEndpoint` in the FHIR Parameters resource request body of a `$export` (as described by the IG) and the `/bulkstatus/<id>/kickoff-import` endpoint (experimental).

##### `$export` with Bulk Submit Request Body

The `bulk-export-server` supports the triggering of a Bulk Submit Operation as described by the Draft Bulk Submit IG's [Relationship to Bulk Export section](https://hackmd.io/@argonaut/rJoqHZrPle#Relationship-to-Bulk-Export).

###### Request

`GET http://localhost:3001/$export`

###### Parameters

The request body must be a valid FHIR Parameters resource with the following attributes:

- `bulkSubmitEndpoint`
- `bulkSubmitStatusEndpoint`

Once the `$export` is complete, the resulting export manifest url will be used as the `manifestUrl` in a `$bulk-submit` request to the `bulkSubmitEndpoint` supplied in the original `$export` request.

Example:

```json
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "bulkSubmitEndpoint",
      "valueString": "http://localhost:3000/4_0_1/$bulk-submit"
    },
    {
      "name": "bulkSubmitStatusEndpoint",
      "valueString": "http://localhost:3000/4_0_1/$bulk-submit-status"
    }
  ]
}
```

##### `kickoff-import` Endpoint

The `bulk-export-server` also supports an experimental `kickoff-import` endpoint that is NOT described in the Draft Bulk Submit IG.

The `kickoff-import` workflow starts with a normal `$export` request:

###### Request

`GET http://localhost:3001/$export`

The `bulkstatus` endpoint that is found in the `Content-Location` response header is then used to kickoff the bulk-submit by adding `/kickoff-import` to the end of the URL in a GET request:

###### Request

`GET http://localhost:3001/bulkstatus/7f0ca2ad-2747-4430-b2ed-5b751a0bfc05/kickoff-import`
