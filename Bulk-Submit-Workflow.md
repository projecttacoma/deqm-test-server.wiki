## Bulk Submit Workflow

Note: The Bulk Submit workflow is a work in progress and may change as the specification evolves and is tested further.


***


The following Wiki page details how the `deqm-test-server` can be used as a Data Recipient in a Bulk Submit workflow with [`bulk-export-server`](https://github.com/projecttacoma/bulk-export-server) as the Data Provider. This page also details how [`synthea`](https://github.com/synthetichealth/synthea) can be used in this workflow to generate larger amounts of patient data for testing purposes. The Bulk Submit workflow is detailed by the [Draft Bulk Submit IG](https://hackmd.io/@argonaut/rJoqHZrPle#FHIR-Bulk-Submit-Operation---Draft).

### Bulk Export

The [Draft Bulk Submit IG's section on Bulk Submit's Relationship to Bulk Export](https://hackmd.io/@argonaut/rJoqHZrPle#Relationship-to-Bulk-Export) lists 3 ways the Bulk Submit operation can be used. The workflow between `deqm-test-server` and `bulk-export-server` currently has two implemented:

1. Standalone context with pre-generated FHIR data set.
2. Triggered directly by the Bulk Export Server WITHOUT the export being initiated by the data recipient.