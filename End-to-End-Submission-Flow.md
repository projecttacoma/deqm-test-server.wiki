# Systems in End to End Submission Flow

* **Client:** Gathers data of interest, then assembles and executes `submit-data` request
* **EHR:** Data source for Client, implements FHIR API that supports query parameters needed to gather data of interest
* **Receiving Server:** Receives and stores data of interest, calculates measures and care gap reports
* **Auth Server:** OAuth2 implementation to provide access control for Receiving Server
* **Program Server:** Provides functionality related to a specific quality program

## The submit-data operation
The client executes the submit-data FHIR operation, which submits data-of-interest for a measure. Check out the [operation spec](https://www.hl7.org/fhir/measure-operation-submit-data.html) for more information and examples. 