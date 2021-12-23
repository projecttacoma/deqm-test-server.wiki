1) **Client** queries `$data-requirements` endpoint for `Measure`
* **Receiving Server** returns `Library` with populated `dataRequirement`
2) **Client** creates queries from `Library.dataRequirement`, and queries EHR for data of interest
*  **EHR** processes queries and returns data needed
3) **Client** creates `MeasureReport`, `Provenance` resource (w/empty target)
4) **Client** creates `Parameters` resource with embedded `MeasureReport`, resources
5) **Client** authenticates with **Auth Server**, and receives an `authorization token`
6) **Client** executes `$submit-data` on **Receiving System** with `Parameters` resource, `X-Provenance` header, and `authorization token`