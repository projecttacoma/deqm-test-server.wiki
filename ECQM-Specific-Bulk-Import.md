# eCQM-Specific Bulk Data Import

**Note**: The bulk data work on this server is very much a work in progress, and may change as the specification evolves and is tested further.

---

## Summary
eCQM-specific bulk import is a method of conducting a bulk import operation based on the data requirements of a FHIR Measure. With a standard bulk import request, data is filtered before import using the FHIR Parameters object passed in by the user. If the intention of importing data is to run a specific measure, creating a Parameters object that imports only the resources of interest for that measure can be cumbersome. By providing a `data-collection` FHIR MeasureReport resource which references a measure by canonical URL, eCQM-specific bulk import will calculate the data requirements for that measure and kick off a modified bulk import request that imports only the data that fulfills these data requirements

## Kickoff
eCQM-specific bulk import requests can be kicked off using the `$submit-data` endpoint; however, an eCQM-specific bulk import request differs from a standard `$submit-data` request in a few key places.

### Request
eCQM-specific bulk import requests should:

- Be of type `POST`
- Be sent to the `$submit-data` endpoint
- Specify a MeasureId in the URL which matches the id of the measure referenced by canonical url in the request body
- Example eCQM-specific bulk import request: `POST http://localhost:3000/4_0_1/Measure/<measure-id>/$submit-data`
- Example standard `$submit-data` request: `POST http://localhost:3000/4_0_1/Measure/$submit-data`

### Request Headers
`$submit-data` requests use an optional `prefer` header which determines whether the operation will be synchronous or asynchronous. For eCQM-specific bulk import requests, the `prefer` header must be set to `respond-async`.

- Example eCQM-specific bulk import request header:

```JSON
{
    "Content-Type": "application/json+fhir",
    "prefer": "respond-async"
}
```

- Example standard `$submit-data` request headers

```JSON
{
    "Content-Type": "application/json+fhir"
}
```

### Body
As with standard `$submit-data` requests, the body of eCQM-specific bulk import requests must be a FHIR parameters resource that contains **exactly** one MeasureReport resource. Whereas a standard `$submit-data` must contain all resources slated for submission within the request body, an eCQM-specific bulk import request body must contain only a MeasureReport which references the desired measure by canonical URL. The Measure referenced by this MeasureReport must be stored on the server prior to running an eCQM-specific bulk import. Additionally, the body of an eCQM-specific bulk import request must contain **exactly** one parameter within the body of the following form:

```JSON
{
    "name": "exportUrl",
    "valueUrl": "http://example.com/$export"
}
```

where the valueUrl field corresponds to the absolute URL of the bulk export endpoint of the desired bulk export server. Do not include any additional resources in the Parameters object in the request body. Doing so will cause the server to throw an error.

- Example eCQM-specific bulk import request body

This request will import all the resources that fit the data requirements of the FHIR measure with the id `testMeasure` from the bulk export server with bulk export endpoint `"http://example.com/$export"`

```JSON
{
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "exportUrl",
            "valueUrl": "http://example.com/$export" //Absolute URL of bulk export endpoint of desired bulk export server
        },
        {
            "name": "measureReport",
            "resource": {
                "resourceType": "MeasureReport",
                "id": "measurereport-testMeasure",
                "measure": "Measure/testMeasure" //Reference to a measure already stored on the server
                }
        }
    ]
}
```

- Example standard `$submit-data` request body

```JSON
{
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "measureReport",
            "resource": {
                "resourceType": "MeasureReport",
                "id": "measurereport-testMeasure",
                "measure": "Measure/testMeasure"
            }
        },
	{
	    "name": "patient",
	    "resource": {
		"resourceType": "Patient",
		"id": "Patient1"
	    }
        }
    ]
}
```

## Request Responses and Polling

Expected responses and methods for checking the server's progress are identical for eCQM-specific bulk import and standard bulk import. Further information can be found in the [Bulk Data Import](https://github.com/projecttacoma/deqm-test-server/wiki/Bulk-Data-Import#polling) section of the Wiki.

# Architecture

The following diagram depicts the architecture used for eCQM-specific bulk import requests:

![Bulk Import Architecture](https://github.com/projecttacoma/deqm-test-server/raw/main/docs/bulk-submit-data.png)


## Useful References

- [Data Requirements Operation Spec](https://www.hl7.org/fhir/measure-operation-data-requirements.html)
- [FHIR MeasureReport spec](https://www.hl7.org/fhir/measurereport.html)
- [FHIR Parameters Resource spec](https://www.hl7.org/fhir/parameters.html)
- [Submit Data Operation Spec](https://www.hl7.org/fhir/measure-operation-submit-data.html)
