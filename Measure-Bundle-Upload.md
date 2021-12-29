# Prerequisites
For ease of testing, it is recommended to download [Insomnia API Client and Design Tool](https://insomnia.rest) for sending HTTP requests to the server and [Robo 3T](https://robomongo.org) as a GUI for viewing the Mongo database.

# Measure Bundle Upload

1. Run `npm run db:reset` to clear the database and create collections for each of the FHIR resource types supported by the server.
2. Set the request method to `POST`.
3. Set the `"Content-Type"` request header to `"application/json+fhir"`.
4. Use the [EXM130 Connectathon Measure Bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM130-7.3.000/EXM130-7.3.000-bundle.json) as the JSON body of the request.
5. Send the `POST` request to the base URL: `http://localhost:3000/4_0_1/`.

After the request is sent, you should receive a `200 Created` response code. If successful, the response body should be a FHIR Bundle whose entry array contains a response status and location for each resource in the request. The response for the EXM 130 bundle should look similar to the following (note some entries have been removed for brevity):

```json
{
  "resourceType": "Bundle",
  "id": "49186001-7bf5-4800-8dc0-b67c2103693c",
  "type": "transaction-response",
  "link": [{
    "relation": "self",
    "url": "http://localhost:3000"
  }],
  "entry": [{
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
    }
  ]
}
```

Check out the [Connectathon GitHub repository](https://github.com/DBCG/connectathon/tree/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure) for more published measure bundles that can be uploaded to the test server.