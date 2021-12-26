# Prerequisites
For ease of testing, it is recommended to download [Insomnia API Client and Design Tool](https://insomnia.rest) for sending HTTP requests to the server and [Robo 3T](https://robomongo.org) as a GUI for viewing the Mongo database.

# Measure Bundle Upload

1. Run `npm run db:reset` to clear the database and create collections for each of the FHIR resource types supported by the server.
2. Set the request method to `POST`.
3. Set the `"Content-Type"` request header to `"application/json+fhir"`.
4. Use the [EXM130 Connectathon Measure Bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM130-7.3.000/EXM130-7.3.000-bundle.json) as the JSON body of the request.
5. Send the `POST` request to the base URL: `http://localhost:3000/4_0_1/`.

After the request is sent, you should receive a `200 Created` response code. If successful, the response body should be:

```json
{
	"resourceType": "Bundle",
	"id": "49186001-7bf5-4800-8dc0-b67c2103693c",
	"type": "transaction-response",
	"link": [
		{
			"relation": "self",
			"url": "http://localhost:3000"
		}
	],
	"entry": [
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.114222.4.11.836"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.114222.4.11.837"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Encounter/numer-EXM130-4"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1001"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/MeasureReport/measurereport-numer-EXM130"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1020"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1016"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-Hospice-2.0.000"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/MeasureReport/measurereport-denom-EXM130"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1019"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Patient/denom-EXM130"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1010"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1011"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Procedure/denom-EXM130-2"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1025"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1001"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1023"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Measure/measure-EXM130-7.3.000"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Encounter/denom-EXM130-1"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-EXM130-7.3.000"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113762.1.4.1111.143"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1038"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-SupplementalDataElements-2.0.0"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113762.1.4.1"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.526.3.1240"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113762.1.4.1108.15"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.114222.4.11.3591"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-MATGlobalCommonFunctions-5.0.000"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.666.5.307"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-AdultOutpatientEncounters-2.0.000"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1039"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/ValueSet/2.16.840.1.113883.3.117.1.7.1.292"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/FHIR-ModelInfo"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Patient/numer-EXM130"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Library/library-FHIRHelpers-4.0.1"
			}
		},
		{
			"response": {
				"status": "201 Created",
				"location": "4_0_1/Procedure/numer-EXM130-1"
			}
		}
	]
}
```

Check out the [Connectathon GitHub repository](https://github.com/DBCG/connectathon/tree/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure) for more published measure bundles that can be uploaded to the test server.