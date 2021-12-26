# `$evaluate-measure`

This operation calculates a measure for a given patient. Currently, individual and population measure reports are supported.

Required parameters include:

- `periodStart`: start of the measurement period
- `periodEnd`: end of the measurement period
- `subject`: subject for which the measure will be calculated (unless a `population` `reportType` is specified)

Currently, `measure`, `practitioner`, and `lastReceivedOn` parameters are not supported by the test server. The `subject-list` `reportType` is not supported by the test server - only `individual` and `population` `reportTypes` are supported at this time.

## Sending a GET request to $evaluate-measure
As an example, let's retrieve an individual measure report for the patient with identifier `numer-EXM130` in the EXM130 bundle, using the measure from the bundle with identifier `measure-EXM130-7.3.000`. The following request would be sent to the server:

```
GET http://localhost:3000/4_0_1/Measure/measure-EXM130-7.3.000/$evaluate-measure?subject=numer-EXM130&periodStart=2019-01-01&periodEnd=2019-12-31
```

The response should return a FHIR MeasureReport with measure score 1 since patient `numer-EXM130` is in the numerator in the year 2019. 

The response for this operation is as follows:

```json
{
	"id": "316b86e4-c640-4d98-93a4-f19424c84554",
	"resourceType": "MeasureReport",
	"period": {
		"start": "2019-01-01",
		"end": "2019-12-31"
	},
	"status": "complete",
	"type": "individual",
	"measure": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130",
	"contained": [
		{
			"resourceType": "Observation",
			"code": {
				"text": "sde-ethnicity"
			},
			"id": "bbcadd28-32de-43b1-9bf9-698c758e1ac6",
			"status": "final",
			"extension": [
				{
					"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
					"extension": [
						{
							"url": "measure",
							"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
						},
						{
							"url": "populationId",
							"valueString": "sde-ethnicity"
						}
					]
				}
			],
			"valueCodeableConcept": {
				"coding": [
					{
						"system": "urn:oid:2.16.840.1.113883.6.238",
						"code": "2135-2",
						"display": "Hispanic or Latino"
					}
				]
			}
		},
		{
			"resourceType": "Observation",
			"code": {
				"text": "sde-payer"
			},
			"id": "02304ce3-f5a6-4bcd-8b67-5bdf224c8217",
			"status": "final",
			"extension": [
				{
					"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
					"extension": [
						{
							"url": "measure",
							"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
						},
						{
							"url": "populationId",
							"valueString": "sde-payer"
						}
					]
				}
			],
			"valueCodeableConcept": {
				"coding": []
			}
		},
		{
			"resourceType": "Observation",
			"code": {
				"text": "sde-race"
			},
			"id": "cd0763da-9a09-4f07-b7eb-2f183a4576a3",
			"status": "final",
			"extension": [
				{
					"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
					"extension": [
						{
							"url": "measure",
							"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
						},
						{
							"url": "populationId",
							"valueString": "sde-race"
						}
					]
				}
			],
			"valueCodeableConcept": {
				"coding": [
					{
						"system": "urn:oid:2.16.840.1.113883.6.238",
						"code": "2028-9",
						"display": "Asian"
					}
				]
			}
		},
		{
			"resourceType": "Observation",
			"code": {
				"text": "sde-sex"
			},
			"id": "b0d4ef99-60a2-4114-b3df-edb0e6dc6f67",
			"status": "final",
			"extension": [
				{
					"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
					"extension": [
						{
							"url": "measure",
							"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
						},
						{
							"url": "populationId",
							"valueString": "sde-sex"
						}
					]
				}
			],
			"valueCodeableConcept": {
				"coding": [
					{
						"system": "http://hl7.org/fhir/v3/AdministrativeGender",
						"code": "M",
						"display": "Male"
					}
				]
			}
		}
	],
	"text": {
		"status": "generated",
		"div": "<div><h2>Population Group: group-1</h2><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"26\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Ethnicity&quot;:\r\n  </span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Ethnicity&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;SDE Payer&quot;:\r\n  </span><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"27\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>SDE</span></span><span>.</span><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;SDE Payer&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Race&quot;:\r\n  </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Race&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"35\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Sex&quot;:\r\n  </span><span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Sex&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"37\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"36\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\">define &quot;Denominator&quot;:\r\n\ttrue</span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"54\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Flexible Sigmoidoscopy Performed&quot;:\r\n\t</span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Flexible Sigmoidoscopy&quot;</span></span><span>]</span></span></span><span> FlexibleSigmoidoscopy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FlexibleSigmoidoscopy</span></span><span>.</span><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FlexibleSigmoidoscopy</span></span><span>.</span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ends </span><span data-ref-id=\"50\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>5 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"48\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"71\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;CT Colonography Performed&quot;:\r\n\t</span><span data-ref-id=\"70\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;CT Colonography&quot;</span></span><span>]</span></span></span><span> Colonography</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"60\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"57\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colonography</span></span><span>.</span><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"61\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colonography</span></span><span>.</span><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ends </span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>5 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"66\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"87\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Total Colectomy Performed&quot;:\r\n\t</span><span data-ref-id=\"86\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"73\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Total Colectomy&quot;</span></span><span>]</span></span></span><span> Colectomy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"77\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"75\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"74\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colectomy</span></span><span>.</span><span data-ref-id=\"75\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"76\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"78\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"80\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"79\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colectomy</span></span><span>.</span><span data-ref-id=\"80\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> starts on or before </span><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"82\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"98\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Malignant Neoplasm Ever&quot;:\r\n\t</span><span data-ref-id=\"97\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"89\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Condition: </span><span><span>&quot;Malignant Neoplasm of Colon&quot;</span></span><span>]</span></span></span><span> ColorectalCancer</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"93\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"90\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"93\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"92\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"91\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ColorectalCancer</span></span><span>.</span><span data-ref-id=\"92\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>onset</span></span></span><span>)</span></span></span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> starts on or before </span><span data-ref-id=\"95\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"94\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"121\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Fecal Occult Blood Test Performed&quot;:\r\n\t</span><span data-ref-id=\"120\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"100\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"99\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"99\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Observation: </span><span><span>&quot;Fecal Occult Blood Test (FOBT)&quot;</span></span><span>]</span></span></span><span> FecalOccultResult</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"119\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"119\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"112\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"108\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"102\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"101\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"102\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> in </span><span data-ref-id=\"107\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{</span><span data-ref-id=\"103\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;final&#x27;</span></span><span>, </span><span data-ref-id=\"104\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;amended&#x27;</span></span><span>, </span><span data-ref-id=\"105\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;corrected&#x27;</span></span><span>, </span><span data-ref-id=\"106\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;preliminary&#x27;</span></span><span>}</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"111\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"110\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"109\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"110\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>value</span></span></span><span> is not null</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"118\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"116\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"113\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"116\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"115\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"114\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"115\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>effective</span></span></span><span>)</span></span></span><span data-ref-id=\"118\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> during day of </span><span data-ref-id=\"117\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"146\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Fecal Immunochemical Test DNA&quot;:\r\n\t</span><span data-ref-id=\"145\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"123\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"122\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"122\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Observation: </span><span><span>&quot;FIT DNA&quot;</span></span><span>]</span></span></span><span> FitDNA</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"144\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"144\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"135\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"131\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"125\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"124\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"125\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> in </span><span data-ref-id=\"130\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{</span><span data-ref-id=\"126\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;final&#x27;</span></span><span>, </span><span data-ref-id=\"127\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;amended&#x27;</span></span><span>, </span><span data-ref-id=\"128\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;corrected&#x27;</span></span><span>, </span><span data-ref-id=\"129\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;preliminary&#x27;</span></span><span>}</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"134\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"133\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"132\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"133\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>value</span></span></span><span> is not null</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"143\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"139\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"136\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"139\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"138\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"137\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"138\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>effective</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"143\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>occurs </span><span data-ref-id=\"142\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>3 years</span></span><span> or less on or before day of</span></span><span> </span><span data-ref-id=\"141\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"140\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"163\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Colonoscopy Performed&quot;:\r\n\t</span><span data-ref-id=\"162\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"148\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"147\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"147\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>[Procedure: </span><span><span>&quot;Colonoscopy&quot;</span></span><span>]</span></span></span><span> Colonoscopy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"161\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"161\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"152\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"150\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"149\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Colonoscopy</span></span><span>.</span><span data-ref-id=\"150\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"151\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t  and </span><span data-ref-id=\"160\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"156\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"153\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Global</span></span><span>.</span><span data-ref-id=\"156\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"155\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"154\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Colonoscopy</span></span><span>.</span><span data-ref-id=\"155\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"160\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ends </span><span data-ref-id=\"159\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>10 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"158\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>end of </span><span data-ref-id=\"157\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"178\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Numerator&quot;:\r\n\t</span><span data-ref-id=\"177\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"174\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"171\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"168\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"165\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>exists </span><span data-ref-id=\"164\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Colonoscopy Performed&quot;</span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"167\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"166\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Fecal Occult Blood Test Performed&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"170\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"169\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Flexible Sigmoidoscopy Performed&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"173\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"172\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Fecal Immunochemical Test DNA&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"176\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"175\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;CT Colonography Performed&quot;</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"187\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Denominator Exclusion&quot;:\r\n\t</span><span data-ref-id=\"186\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"183\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"180\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"179\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Hospice</span></span><span>.</span><span data-ref-id=\"180\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Has Hospice&quot;</span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"182\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"181\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Malignant Neoplasm Ever&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"185\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"184\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Total Colectomy Performed&quot;</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"204\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Initial Population&quot;:\r\n\t</span><span data-ref-id=\"203\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"199\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"195\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"188\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Global</span></span><span>.</span><span data-ref-id=\"195\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;CalendarAgeInYearsAt&quot;(</span><span data-ref-id=\"192\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"189\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"192\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ToDate(</span><span data-ref-id=\"191\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"190\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Patient</span></span><span>.</span><span data-ref-id=\"191\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>birthDate</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"194\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>start of </span><span data-ref-id=\"193\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span><span>)</span></span></span><span> in </span><span data-ref-id=\"198\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"196\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\">Interval[50, 75]</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"202\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>exists </span><span data-ref-id=\"201\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"200\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>AdultOutpatientEncounters</span></span><span>.</span><span data-ref-id=\"201\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Qualifying Encounters&quot;</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"14\" style=\"\"><span>define function ToInterval(period </span><span data-ref-id=\"2\" style=\"\"><span>FHIR.Period</span></span><span>):\r\n    </span><span data-ref-id=\"13\" style=\"\"><span data-ref-id=\"13\" style=\"\"><span>if </span><span data-ref-id=\"4\" style=\"\"><span data-ref-id=\"3\" style=\"\"><span>period</span></span><span> is null</span></span><span data-ref-id=\"5\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"12\" style=\"\"><span>Interval[</span><span data-ref-id=\"8\" style=\"\"><span data-ref-id=\"7\" style=\"\"><span data-ref-id=\"6\" style=\"\"><span>period</span></span><span>.</span><span data-ref-id=\"7\" style=\"\"><span>&quot;start&quot;</span></span></span><span>.</span><span data-ref-id=\"8\" style=\"\"><span>value</span></span></span><span>, </span><span data-ref-id=\"11\" style=\"\"><span data-ref-id=\"10\" style=\"\"><span data-ref-id=\"9\" style=\"\"><span>period</span></span><span>.</span><span data-ref-id=\"10\" style=\"\"><span>&quot;end&quot;</span></span></span><span>.</span><span data-ref-id=\"11\" style=\"\"><span>value</span></span></span><span>]</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"27\" style=\"\"><span>define function ToQuantity(quantity </span><span data-ref-id=\"15\" style=\"\"><span>FHIR.Quantity</span></span><span>):\r\n    </span><span data-ref-id=\"26\" style=\"\"><span data-ref-id=\"26\" style=\"\"><span>if </span><span data-ref-id=\"17\" style=\"\"><span data-ref-id=\"16\" style=\"\"><span>quantity</span></span><span> is null</span></span><span data-ref-id=\"18\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"25\" style=\"\"><span>System.Quantity { </span><span><span>value: </span><span data-ref-id=\"21\" style=\"\"><span data-ref-id=\"20\" style=\"\"><span data-ref-id=\"19\" style=\"\"><span>quantity</span></span><span>.</span><span data-ref-id=\"20\" style=\"\"><span>value</span></span></span><span>.</span><span data-ref-id=\"21\" style=\"\"><span>value</span></span></span></span><span>, </span><span><span>unit: </span><span data-ref-id=\"24\" style=\"\"><span data-ref-id=\"23\" style=\"\"><span data-ref-id=\"22\" style=\"\"><span>quantity</span></span><span>.</span><span data-ref-id=\"23\" style=\"\"><span>unit</span></span></span><span>.</span><span data-ref-id=\"24\" style=\"\"><span>value</span></span></span></span><span> }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"59\" style=\"\"><span>define function ToCode(coding </span><span data-ref-id=\"41\" style=\"\"><span>FHIR.Coding</span></span><span>):\r\n    </span><span data-ref-id=\"58\" style=\"\"><span data-ref-id=\"58\" style=\"\"><span>if </span><span data-ref-id=\"43\" style=\"\"><span data-ref-id=\"42\" style=\"\"><span>coding</span></span><span> is null</span></span><span data-ref-id=\"44\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"57\" style=\"\"><span>System.Code {\r\n          </span><span><span>code: </span><span data-ref-id=\"47\" style=\"\"><span data-ref-id=\"46\" style=\"\"><span data-ref-id=\"45\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"46\" style=\"\"><span>code</span></span></span><span>.</span><span data-ref-id=\"47\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>system: </span><span data-ref-id=\"50\" style=\"\"><span data-ref-id=\"49\" style=\"\"><span data-ref-id=\"48\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"49\" style=\"\"><span>system</span></span></span><span>.</span><span data-ref-id=\"50\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>version: </span><span data-ref-id=\"53\" style=\"\"><span data-ref-id=\"52\" style=\"\"><span data-ref-id=\"51\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"52\" style=\"\"><span>version</span></span></span><span>.</span><span data-ref-id=\"53\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>display: </span><span data-ref-id=\"56\" style=\"\"><span data-ref-id=\"55\" style=\"\"><span data-ref-id=\"54\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"55\" style=\"\"><span>display</span></span></span><span>.</span><span data-ref-id=\"56\" style=\"\"><span>value</span></span></span></span><span>\r\n        }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"75\" style=\"\"><span>define function ToConcept(concept </span><span data-ref-id=\"60\" style=\"\"><span>FHIR.CodeableConcept</span></span><span>):\r\n    </span><span data-ref-id=\"74\" style=\"\"><span data-ref-id=\"74\" style=\"\"><span>if </span><span data-ref-id=\"62\" style=\"\"><span data-ref-id=\"61\" style=\"\"><span>concept</span></span><span> is null</span></span><span data-ref-id=\"63\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"73\" style=\"\"><span>System.Concept {\r\n            </span><span><span>codes: </span><span data-ref-id=\"69\" style=\"\"><span><span data-ref-id=\"65\" style=\"\"><span data-ref-id=\"64\" style=\"\"><span><span>concept.coding</span></span></span><span> C</span></span></span><span> </span><span data-ref-id=\"68\" style=\"\"><span>return </span><span data-ref-id=\"67\" style=\"\"><span>ToCode(</span><span data-ref-id=\"66\" style=\"\"><span>C</span></span><span>)</span></span></span></span></span><span>,\r\n            </span><span><span>display: </span><span data-ref-id=\"72\" style=\"\"><span data-ref-id=\"71\" style=\"\"><span data-ref-id=\"70\" style=\"\"><span>concept</span></span><span>.</span><span data-ref-id=\"71\" style=\"\"><span>text</span></span></span><span>.</span><span data-ref-id=\"72\" style=\"\"><span>value</span></span></span></span><span>\r\n        }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"79\" style=\"\"><span>define function ToString(value </span><span data-ref-id=\"76\" style=\"\"><span>AccountStatus</span></span><span>): </span><span data-ref-id=\"78\" style=\"\"><span data-ref-id=\"78\" style=\"\"><span data-ref-id=\"77\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"78\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"1075\" style=\"\"><span>define function ToDate(value </span><span data-ref-id=\"1072\" style=\"\"><span>date</span></span><span>): </span><span data-ref-id=\"1074\" style=\"\"><span data-ref-id=\"1074\" style=\"\"><span data-ref-id=\"1073\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"1074\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"1079\" style=\"\"><span>define function ToDateTime(value </span><span data-ref-id=\"1076\" style=\"\"><span>dateTime</span></span><span>): </span><span data-ref-id=\"1078\" style=\"\"><span data-ref-id=\"1078\" style=\"\"><span data-ref-id=\"1077\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"1078\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Has Hospice&quot;:\r\n\t</span><span data-ref-id=\"71\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n    </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"18\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Encounter Inpatient&quot;</span></span><span>]</span></span></span><span> DischargeHospice</span></span></span><span>\r\n\t\t\t</span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"34\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"22\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"20\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"19\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"20\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"21\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;finished&#x27;</span></span></span><span>\r\n\t\t    and </span><span data-ref-id=\"33\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n\t        </span><span data-ref-id=\"33\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"27\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"25\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"24\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"23\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"24\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>hospitalization</span></span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>dischargeDisposition</span></span></span><span> ~ </span><span data-ref-id=\"26\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Discharge to home for hospice care (procedure)&quot;</span></span></span><span>\r\n\t\t\t\t    or </span><span data-ref-id=\"32\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"30\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>hospitalization</span></span></span><span>.</span><span data-ref-id=\"30\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>dischargeDisposition</span></span></span><span> ~ </span><span data-ref-id=\"31\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Discharge to healthcare facility for hospice care (procedure)&quot;</span></span></span></span><span>\r\n\t    \t)</span></span></span><span>\r\n\t\t\t\tand </span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>period</span></span></span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> ends during </span><span data-ref-id=\"37\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n\t)</span></span></span><span>\r\n    or </span><span data-ref-id=\"54\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n      </span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[ServiceRequest: </span><span><span>&quot;Hospice care ambulatory&quot;</span></span><span>]</span></span></span><span> HospiceOrder</span></span></span><span>\r\n        </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospiceOrder</span></span><span>.</span><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>intent</span></span></span><span> &#x3D; </span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;order&#x27;</span></span></span><span>\r\n            and </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"48\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospiceOrder</span></span><span>.</span><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>authoredOn</span></span></span><span> in </span><span data-ref-id=\"50\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n    )</span></span></span></span><span>\r\n    or </span><span data-ref-id=\"70\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n      </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"57\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Hospice care ambulatory&quot;</span></span><span>]</span></span></span><span> HospicePerformed</span></span></span><span>\r\n        </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"61\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospicePerformed</span></span><span>.</span><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"60\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n          and </span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospicePerformed</span></span><span>.</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> overlaps </span><span data-ref-id=\"66\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n    )</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"113\" style=\"\"><span>define function &quot;ToDate&quot;(Value </span><span data-ref-id=\"99\" style=\"\"><span>DateTime</span></span><span>):\r\n\t</span><span data-ref-id=\"112\" style=\"\"><span data-ref-id=\"112\" style=\"\"><span>DateTime(</span><span data-ref-id=\"101\" style=\"\"><span>year from </span><span data-ref-id=\"100\" style=\"\"><span>Value</span></span></span><span>, </span><span data-ref-id=\"103\" style=\"\"><span>month from </span><span data-ref-id=\"102\" style=\"\"><span>Value</span></span></span><span>, </span><span data-ref-id=\"105\" style=\"\"><span>day from </span><span data-ref-id=\"104\" style=\"\"><span>Value</span></span></span><span data-ref-id=\"106\" style=\"\">, 0, 0, 0, 0, </span><span data-ref-id=\"111\" style=\"\"><span>timezoneoffset from </span><span data-ref-id=\"110\" style=\"\"><span>Value</span></span></span><span>)</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"147\" style=\"\"><span>define function &quot;CalendarAgeInYearsAt&quot;(BirthDateTime </span><span data-ref-id=\"140\" style=\"\"><span>DateTime</span></span><span>, AsOf </span><span data-ref-id=\"141\" style=\"\"><span>DateTime</span></span><span>):\r\n\t</span><span data-ref-id=\"146\" style=\"\"><span data-ref-id=\"146\" style=\"\"><span>years between </span><span data-ref-id=\"143\" style=\"\"><span>ToDate(</span><span data-ref-id=\"142\" style=\"\"><span>BirthDateTime</span></span><span>)</span></span><span>and </span><span data-ref-id=\"145\" style=\"\"><span>ToDate(</span><span data-ref-id=\"144\" style=\"\"><span>AsOf</span></span><span>)</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"443\" style=\"\"><span>define function &quot;Normalize Interval&quot;(choice </span><span data-ref-id=\"316\" style=\"\"><span>Choice&lt;</span><span data-ref-id=\"309\" style=\"\"><span>FHIR.dateTime</span></span><span>, </span><span data-ref-id=\"310\" style=\"\"><span>FHIR.Period</span></span><span>, </span><span data-ref-id=\"311\" style=\"\"><span>FHIR.Timing</span></span><span>, </span><span data-ref-id=\"312\" style=\"\"><span>FHIR.instant</span></span><span>, </span><span data-ref-id=\"313\" style=\"\"><span>FHIR.string</span></span><span>, </span><span data-ref-id=\"314\" style=\"\"><span>FHIR.Age</span></span><span>, </span><span data-ref-id=\"315\" style=\"\"><span>FHIR.Range</span></span><span>&gt;</span></span><span>):\r\n  </span><span data-ref-id=\"442\" style=\"\"><span data-ref-id=\"442\" style=\"\"><span>case\r\n\t  </span><span data-ref-id=\"331\" style=\"\"><span>when </span><span data-ref-id=\"319\" style=\"\"><span data-ref-id=\"317\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"318\" style=\"\"><span>FHIR.dateTime</span></span></span><span> then\r\n    \t</span><span data-ref-id=\"330\" style=\"\"><span>Interval[</span><span data-ref-id=\"324\" style=\"\"><span data-ref-id=\"320\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"324\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"323\" style=\"\"><span data-ref-id=\"321\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"322\" style=\"\"><span>FHIR.dateTime</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"329\" style=\"\"><span data-ref-id=\"325\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"329\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"328\" style=\"\"><span data-ref-id=\"326\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"327\" style=\"\"><span>FHIR.dateTime</span></span></span><span>)</span></span></span><span>]</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"340\" style=\"\"><span>when </span><span data-ref-id=\"334\" style=\"\"><span data-ref-id=\"332\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"333\" style=\"\"><span>FHIR.Period</span></span></span><span> then\r\n  \t\t</span><span data-ref-id=\"339\" style=\"\"><span data-ref-id=\"335\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"339\" style=\"\"><span>ToInterval(</span><span data-ref-id=\"338\" style=\"\"><span data-ref-id=\"336\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"337\" style=\"\"><span>FHIR.Period</span></span></span><span>)</span></span></span></span><span>\r\n\t\t</span><span data-ref-id=\"355\" style=\"\"><span>when </span><span data-ref-id=\"343\" style=\"\"><span data-ref-id=\"341\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"342\" style=\"\"><span>FHIR.instant</span></span></span><span> then\r\n\t\t\t</span><span data-ref-id=\"354\" style=\"\"><span>Interval[</span><span data-ref-id=\"348\" style=\"\"><span data-ref-id=\"344\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"348\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"347\" style=\"\"><span data-ref-id=\"345\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"346\" style=\"\"><span>FHIR.instant</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"353\" style=\"\"><span data-ref-id=\"349\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"353\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"352\" style=\"\"><span data-ref-id=\"350\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"351\" style=\"\"><span>FHIR.instant</span></span></span><span>)</span></span></span><span>]</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"382\" style=\"\"><span>when </span><span data-ref-id=\"358\" style=\"\"><span data-ref-id=\"356\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"357\" style=\"\"><span>FHIR.Age</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"381\" style=\"\"><span>Interval[</span><span data-ref-id=\"368\" style=\"\"><span data-ref-id=\"362\" style=\"\"><span data-ref-id=\"359\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"362\" style=\"\"><span>ToDate(</span><span data-ref-id=\"361\" style=\"\"><span data-ref-id=\"360\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"361\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"367\" style=\"\"><span data-ref-id=\"363\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"367\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"366\" style=\"\"><span data-ref-id=\"364\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"365\" style=\"\"><span>FHIR.Age</span></span></span><span>)</span></span></span></span><span>,\r\n\t\t\t  </span><span data-ref-id=\"380\" style=\"\"><span data-ref-id=\"378\" style=\"\"><span data-ref-id=\"372\" style=\"\"><span data-ref-id=\"369\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"372\" style=\"\"><span>ToDate(</span><span data-ref-id=\"371\" style=\"\"><span data-ref-id=\"370\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"371\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"377\" style=\"\"><span data-ref-id=\"373\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"377\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"376\" style=\"\"><span data-ref-id=\"374\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"375\" style=\"\"><span>FHIR.Age</span></span></span><span>)</span></span></span></span><span> + </span><span data-ref-id=\"379\" style=\"\"><span>1 year</span></span></span><span>)</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"411\" style=\"\"><span>when </span><span data-ref-id=\"385\" style=\"\"><span data-ref-id=\"383\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"384\" style=\"\"><span>FHIR.Range</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"410\" style=\"\"><span>Interval[</span><span data-ref-id=\"396\" style=\"\"><span data-ref-id=\"389\" style=\"\"><span data-ref-id=\"386\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"389\" style=\"\"><span>ToDate(</span><span data-ref-id=\"388\" style=\"\"><span data-ref-id=\"387\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"388\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"395\" style=\"\"><span data-ref-id=\"390\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"395\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"394\" style=\"\"><span data-ref-id=\"393\" style=\"\"><span>(</span><span data-ref-id=\"393\" style=\"\"><span data-ref-id=\"391\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"392\" style=\"\"><span>FHIR.Range</span></span></span><span>)</span></span><span>.</span><span data-ref-id=\"394\" style=\"\"><span>low</span></span></span><span>)</span></span></span></span><span>,\r\n\t\t\t  </span><span data-ref-id=\"409\" style=\"\"><span data-ref-id=\"407\" style=\"\"><span data-ref-id=\"400\" style=\"\"><span data-ref-id=\"397\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"400\" style=\"\"><span>ToDate(</span><span data-ref-id=\"399\" style=\"\"><span data-ref-id=\"398\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"399\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"406\" style=\"\"><span data-ref-id=\"401\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"406\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"405\" style=\"\"><span data-ref-id=\"404\" style=\"\"><span>(</span><span data-ref-id=\"404\" style=\"\"><span data-ref-id=\"402\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"403\" style=\"\"><span>FHIR.Range</span></span></span><span>)</span></span><span>.</span><span data-ref-id=\"405\" style=\"\"><span>high</span></span></span><span>)</span></span></span></span><span> + </span><span data-ref-id=\"408\" style=\"\"><span>1 year</span></span></span><span>)</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"424\" style=\"\"><span>when </span><span data-ref-id=\"414\" style=\"\"><span data-ref-id=\"412\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"413\" style=\"\"><span>FHIR.Timing</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"423\" style=\"\"><span>Message(</span><span data-ref-id=\"418\" style=\"\"><span data-ref-id=\"415\" style=\"\">null as </span><span data-ref-id=\"417\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"416\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span data-ref-id=\"419\" style=\"\">, true, </span><span data-ref-id=\"420\" style=\"\"><span>&#x27;1&#x27;</span></span><span>, </span><span data-ref-id=\"421\" style=\"\"><span>&#x27;Error&#x27;</span></span><span>, </span><span data-ref-id=\"422\" style=\"\"><span>&#x27;Cannot compute a single interval from a Timing type&#x27;</span></span><span>)</span></span></span><span>\r\n    </span><span data-ref-id=\"437\" style=\"\"><span>when </span><span data-ref-id=\"427\" style=\"\"><span data-ref-id=\"425\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"426\" style=\"\"><span>FHIR.string</span></span></span><span> then\r\n      </span><span data-ref-id=\"436\" style=\"\"><span>Message(</span><span data-ref-id=\"431\" style=\"\"><span data-ref-id=\"428\" style=\"\">null as </span><span data-ref-id=\"430\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"429\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span data-ref-id=\"432\" style=\"\">, true, </span><span data-ref-id=\"433\" style=\"\"><span>&#x27;1&#x27;</span></span><span>, </span><span data-ref-id=\"434\" style=\"\"><span>&#x27;Error&#x27;</span></span><span>, </span><span data-ref-id=\"435\" style=\"\"><span>&#x27;Cannot compute an interval from a String value&#x27;</span></span><span>)</span></span></span><span>\r\n\t\telse\r\n\t\t\t</span><span data-ref-id=\"441\" style=\"\"><span data-ref-id=\"438\" style=\"\">null as </span><span data-ref-id=\"440\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"439\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span>\r\n\tend</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Qualifying Encounters&quot;:\r\n\t</span><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"23\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"18\" style=\"\"><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>[Encounter: </span><span><span>&quot;Office Visit&quot;</span></span><span>]</span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"15\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Annual Wellness Visit&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Preventive Care Services - Established Office Visit, 18 and Up&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"19\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Preventive Care Services-Initial Office Visit, 18 and Up&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"21\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Home Healthcare Services&quot;</span></span><span>]</span></span></span><span>\r\n  )</span></span><span> ValidEncounter</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ValidEncounter</span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>period</span></span></span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"> during </span><span data-ref-id=\"26\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span><span>\r\n  \t\tand </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"28\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ValidEncounter</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>status</span></span></span><span>  &#x3D; </span><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;finished&#x27;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Ethnicity&quot;:\r\n  </span><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"18\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"17\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(</span><span data-ref-id=\"17\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>flatten </span><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"8\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"7\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span>Patient.extension</span></span></span><span> Extension</span></span></span><span>\r\n      </span><span data-ref-id=\"12\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"12\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"10\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"9\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"10\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"11\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity&#x27;</span></span></span></span><span>\r\n        </span><span data-ref-id=\"15\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"13\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>extension</span></span></span></span></span><span>\r\n  )</span></span></span><span>)</span></span><span> E</span></span></span><span>\r\n    </span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"19\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"21\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;ombCategory&#x27;</span></span></span><span>\r\n      or </span><span data-ref-id=\"26\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"23\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;detailed&#x27;</span></span></span></span></span><span>\r\n    </span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"28\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>value</span></span></span><span> as </span><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Coding</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;SDE Payer&quot;:\r\n    </span><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Coverage: </span><span><span>type</span></span><span> in </span><span><span>&quot;Payer&quot;</span></span><span>]</span></span></span><span> Payer</span></span></span><span>\r\n      </span><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>return </span><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{\r\n        </span><span><span>code: </span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"37\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Payer</span></span><span>.</span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>type</span></span></span></span><span>,\r\n        </span><span><span>period: </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Payer</span></span><span>.</span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>period</span></span></span></span><span>\r\n      }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"72\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Race&quot;:\r\n  </span><span data-ref-id=\"71\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"56\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"55\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(</span><span data-ref-id=\"55\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>flatten </span><span data-ref-id=\"54\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"54\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"46\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"45\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span>Patient.extension</span></span></span><span> Extension</span></span></span><span>\r\n      </span><span data-ref-id=\"50\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"50\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"48\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"47\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"48\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"49\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/us/core/StructureDefinition/us-core-race&#x27;</span></span></span></span><span>\r\n        </span><span data-ref-id=\"53\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"52\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"51\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"52\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>extension</span></span></span></span></span><span>\r\n  )</span></span></span><span>)</span></span><span> E</span></span></span><span>\r\n    </span><span data-ref-id=\"65\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"65\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"60\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"58\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"57\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"58\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"59\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;ombCategory&#x27;</span></span></span><span>\r\n      or </span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"61\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"62\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"63\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;detailed&#x27;</span></span></span></span></span><span>\r\n    </span><span data-ref-id=\"70\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"69\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"67\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"66\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"67\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>value</span></span></span><span> as </span><span data-ref-id=\"68\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Coding</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"93\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Sex&quot;:\r\n  </span><span data-ref-id=\"92\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>case\r\n    </span><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>when </span><span data-ref-id=\"76\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"74\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"73\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Patient</span></span><span>.</span><span data-ref-id=\"74\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>gender</span></span></span><span> &#x3D; </span><span data-ref-id=\"75\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;male&#x27;</span></span></span><span> then </span><span data-ref-id=\"80\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Code { </span><span><span>code: </span><span data-ref-id=\"77\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;M&#x27;</span></span></span><span>, </span><span><span>system: </span><span data-ref-id=\"78\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/v3/AdministrativeGender&#x27;</span></span></span><span>, </span><span><span>display: </span><span data-ref-id=\"79\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;Male&#x27;</span></span></span><span> }</span></span></span><span>\r\n    </span><span data-ref-id=\"90\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>when </span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"82\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Patient</span></span><span>.</span><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>gender</span></span></span><span> &#x3D; </span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;female&#x27;</span></span></span><span> then </span><span data-ref-id=\"89\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Code { </span><span><span>code: </span><span data-ref-id=\"86\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;F&#x27;</span></span></span><span>, </span><span><span>system: </span><span data-ref-id=\"87\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;http://hl7.org/fhir/v3/AdministrativeGender&#x27;</span></span></span><span>, </span><span><span>display: </span><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;Female&#x27;</span></span></span><span> }</span></span></span><span data-ref-id=\"91\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\">\r\n    else null\r\n  end</span></span></span></code>\n</pre></div>"
	},
	"group": [
		{
			"id": "group-1",
			"population": [
				{
					"count": 1,
					"code": {
						"coding": [
							{
								"system": "http://terminology.hl7.org/CodeSystem/measure-population",
								"code": "initial-population",
								"display": "Initial Population"
							}
						]
					}
				},
				{
					"count": 1,
					"code": {
						"coding": [
							{
								"system": "http://terminology.hl7.org/CodeSystem/measure-population",
								"code": "numerator",
								"display": "Numerator"
							}
						]
					}
				},
				{
					"count": 1,
					"code": {
						"coding": [
							{
								"system": "http://terminology.hl7.org/CodeSystem/measure-population",
								"code": "denominator",
								"display": "Denominator"
							}
						]
					}
				},
				{
					"count": 0,
					"code": {
						"coding": [
							{
								"system": "http://terminology.hl7.org/CodeSystem/measure-population",
								"code": "denominator-exclusion",
								"display": "Denominator Exclusion"
							}
						]
					}
				}
			],
			"measureScore": {
				"value": 1
			}
		}
	],
	"evaluatedResource": [
		{
			"reference": "#bbcadd28-32de-43b1-9bf9-698c758e1ac6"
		},
		{
			"reference": "#02304ce3-f5a6-4bcd-8b67-5bdf224c8217"
		},
		{
			"reference": "#cd0763da-9a09-4f07-b7eb-2f183a4576a3"
		},
		{
			"reference": "#b0d4ef99-60a2-4114-b3df-edb0e6dc6f67"
		},
		{
			"reference": "Patient/numer-EXM130"
		},
		{
			"reference": "Procedure/numer-EXM130-1"
		},
		{
			"reference": "Encounter/numer-EXM130-4"
		}
	],
	"subject": {
		"reference": "Patient/numer-EXM130"
	}
}
```


Check out the [$evaluate-measure operation spec](https://www.hl7.org/fhir/measure-operation-evaluate-measure.html) for more information.

# `$care-gaps`

This operation calculates gaps in care for a given patient against the given measure.

Required parameters include:

- `periodStart`: start of the measurement period
- `periodEnd`: end of the measurement period
- `subject`: subject for which the measure will be calculated
- `status`: status of the care gap

Currently, `topic`, `practitioner`, `organization`, and `program` are not supported by the test server.

## Sending a GET request to $care-gaps
Continuing with our example, let's look at the gaps in care for a patient in the EXM130 bundle. This time, we will examine the patient with id `denom-EXM130`. To do so, send the following request to the server:

```
GET http://localhost:3000/4_0_1/Measure/$care-gaps?measureId=measure-EXM130-7.3.000&subject=denom-EXM130&periodStart=2019-01-01&periodEnd=2019-12-31&status=open
```

The response from this request is as follows:
```json
{
	"resourceType": "Bundle",
	"type": "document",
	"entry": [
		{
			"resource": {
				"resourceType": "Composition",
				"type": {
					"coding": [
						{
							"system": "http://hl7.org/fhir/us/davinci-deqm/CodeSystem/gaps-doc-type",
							"code": "gaps-doc",
							"display": "Gaps in Care Report"
						}
					]
				},
				"author": [
					{
						"reference": "Patient/denom-EXM130"
					}
				],
				"subject": {
					"reference": "Patient/denom-EXM130"
				},
				"date": "2021-12-26T15:35:04.468Z",
				"title": "Gaps in Care Report",
				"status": "preliminary",
				"section": [
					{
						"title": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130",
						"focus": {
							"reference": "MeasureReport/a109c5cd-084b-4867-a3f4-064f00e25b6e"
						},
						"entry": [
							{
								"reference": "DetectedIssue/c0a9b97c-03e8-4845-9ae8-96a49659ecf3"
							}
						]
					}
				]
			}
		},
		{
			"resource": {
				"id": "a109c5cd-084b-4867-a3f4-064f00e25b6e",
				"resourceType": "MeasureReport",
				"period": {
					"start": "2019-01-01",
					"end": "2019-12-31"
				},
				"status": "complete",
				"type": "individual",
				"measure": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130",
				"contained": [
					{
						"resourceType": "Observation",
						"code": {
							"text": "sde-ethnicity"
						},
						"id": "a40b81f5-9362-4565-ba4b-a00dcac9ea06",
						"status": "final",
						"extension": [
							{
								"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
								"extension": [
									{
										"url": "measure",
										"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
									},
									{
										"url": "populationId",
										"valueString": "sde-ethnicity"
									}
								]
							}
						],
						"valueCodeableConcept": {
							"coding": [
								{
									"system": "urn:oid:2.16.840.1.113883.6.238",
									"code": "2135-2",
									"display": "Hispanic or Latino"
								}
							]
						}
					},
					{
						"resourceType": "Observation",
						"code": {
							"text": "sde-payer"
						},
						"id": "8f30c066-6a8c-4c0b-9bde-c168d341ddf4",
						"status": "final",
						"extension": [
							{
								"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
								"extension": [
									{
										"url": "measure",
										"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
									},
									{
										"url": "populationId",
										"valueString": "sde-payer"
									}
								]
							}
						],
						"valueCodeableConcept": {
							"coding": []
						}
					},
					{
						"resourceType": "Observation",
						"code": {
							"text": "sde-race"
						},
						"id": "c8743501-2b56-437a-b88a-53e349895f8e",
						"status": "final",
						"extension": [
							{
								"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
								"extension": [
									{
										"url": "measure",
										"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
									},
									{
										"url": "populationId",
										"valueString": "sde-race"
									}
								]
							}
						],
						"valueCodeableConcept": {
							"coding": [
								{
									"system": "urn:oid:2.16.840.1.113883.6.238",
									"code": "2028-9",
									"display": "Asian"
								}
							]
						}
					},
					{
						"resourceType": "Observation",
						"code": {
							"text": "sde-sex"
						},
						"id": "f73a3cc3-c5eb-479a-b1ab-85a313d97dcb",
						"status": "final",
						"extension": [
							{
								"url": "http://hl7.org/fhir/StructureDefinition/cqf-measureInfo",
								"extension": [
									{
										"url": "measure",
										"valueCanonical": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
									},
									{
										"url": "populationId",
										"valueString": "sde-sex"
									}
								]
							}
						],
						"valueCodeableConcept": {
							"coding": [
								{
									"system": "http://hl7.org/fhir/v3/AdministrativeGender",
									"code": "M",
									"display": "Male"
								}
							]
						}
					}
				],
				"text": {
					"status": "generated",
					"div": "<div><h2>Population Group: group-1</h2><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"26\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Ethnicity&quot;:\r\n  </span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Ethnicity&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;SDE Payer&quot;:\r\n  </span><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"27\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>SDE</span></span><span>.</span><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;SDE Payer&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Race&quot;:\r\n  </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Race&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"35\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Sex&quot;:\r\n  </span><span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>SDE</span></span><span>.</span><span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;SDE Sex&quot;</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"37\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"36\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\">define &quot;Denominator&quot;:\r\n\ttrue</span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"54\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Flexible Sigmoidoscopy Performed&quot;:\r\n\t</span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Flexible Sigmoidoscopy&quot;</span></span><span>]</span></span></span><span> FlexibleSigmoidoscopy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FlexibleSigmoidoscopy</span></span><span>.</span><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FlexibleSigmoidoscopy</span></span><span>.</span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ends </span><span data-ref-id=\"50\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>5 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"48\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"71\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;CT Colonography Performed&quot;:\r\n\t</span><span data-ref-id=\"70\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;CT Colonography&quot;</span></span><span>]</span></span></span><span> Colonography</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"60\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"57\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colonography</span></span><span>.</span><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"61\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colonography</span></span><span>.</span><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ends </span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>5 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"66\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"87\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Total Colectomy Performed&quot;:\r\n\t</span><span data-ref-id=\"86\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"73\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Total Colectomy&quot;</span></span><span>]</span></span></span><span> Colectomy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"77\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"75\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"74\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colectomy</span></span><span>.</span><span data-ref-id=\"75\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"76\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"78\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"80\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"79\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Colectomy</span></span><span>.</span><span data-ref-id=\"80\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> starts on or before </span><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"82\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"98\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Malignant Neoplasm Ever&quot;:\r\n\t</span><span data-ref-id=\"97\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"89\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Condition: </span><span><span>&quot;Malignant Neoplasm of Colon&quot;</span></span><span>]</span></span></span><span> ColorectalCancer</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"93\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"90\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"93\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"92\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"91\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ColorectalCancer</span></span><span>.</span><span data-ref-id=\"92\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>onset</span></span></span><span>)</span></span></span><span data-ref-id=\"96\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> starts on or before </span><span data-ref-id=\"95\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"94\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"121\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Fecal Occult Blood Test Performed&quot;:\r\n\t</span><span data-ref-id=\"120\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"100\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"99\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"99\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Observation: </span><span><span>&quot;Fecal Occult Blood Test (FOBT)&quot;</span></span><span>]</span></span></span><span> FecalOccultResult</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"119\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"119\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"112\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"108\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"102\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"101\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"102\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> in </span><span data-ref-id=\"107\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{</span><span data-ref-id=\"103\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;final&#x27;</span></span><span>, </span><span data-ref-id=\"104\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;amended&#x27;</span></span><span>, </span><span data-ref-id=\"105\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;corrected&#x27;</span></span><span>, </span><span data-ref-id=\"106\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;preliminary&#x27;</span></span><span>}</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"111\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"110\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"109\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"110\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>value</span></span></span><span> is not null</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"118\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"116\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"113\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"116\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"115\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"114\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FecalOccultResult</span></span><span>.</span><span data-ref-id=\"115\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>effective</span></span></span><span>)</span></span></span><span data-ref-id=\"118\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> during day of </span><span data-ref-id=\"117\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"146\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Fecal Immunochemical Test DNA&quot;:\r\n\t</span><span data-ref-id=\"145\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"123\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"122\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"122\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Observation: </span><span><span>&quot;FIT DNA&quot;</span></span><span>]</span></span></span><span> FitDNA</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"144\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"144\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"135\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"131\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"125\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"124\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"125\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> in </span><span data-ref-id=\"130\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{</span><span data-ref-id=\"126\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;final&#x27;</span></span><span>, </span><span data-ref-id=\"127\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;amended&#x27;</span></span><span>, </span><span data-ref-id=\"128\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;corrected&#x27;</span></span><span>, </span><span data-ref-id=\"129\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;preliminary&#x27;</span></span><span>}</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"134\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"133\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"132\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"133\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>value</span></span></span><span> is not null</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"143\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"139\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"136\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"139\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"138\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"137\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>FitDNA</span></span><span>.</span><span data-ref-id=\"138\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>effective</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"143\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>occurs </span><span data-ref-id=\"142\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>3 years</span></span><span> or less on or before day of</span></span><span> </span><span data-ref-id=\"141\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>end of </span><span data-ref-id=\"140\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"163\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Colonoscopy Performed&quot;:\r\n\t</span><span data-ref-id=\"162\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"148\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"147\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"147\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>[Procedure: </span><span><span>&quot;Colonoscopy&quot;</span></span><span>]</span></span></span><span> Colonoscopy</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"161\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"161\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"152\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"150\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"149\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Colonoscopy</span></span><span>.</span><span data-ref-id=\"150\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"151\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n\t\t  and </span><span data-ref-id=\"160\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"156\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"153\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Global</span></span><span>.</span><span data-ref-id=\"156\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"155\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"154\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Colonoscopy</span></span><span>.</span><span data-ref-id=\"155\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>performed</span></span></span><span>)</span></span></span><span> </span><span data-ref-id=\"160\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>ends </span><span data-ref-id=\"159\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>10 years</span></span><span> or less on or before</span></span><span> </span><span data-ref-id=\"158\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>end of </span><span data-ref-id=\"157\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"178\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Numerator&quot;:\r\n\t</span><span data-ref-id=\"177\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"174\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"171\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"168\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"165\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"164\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Colonoscopy Performed&quot;</span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"167\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"166\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Fecal Occult Blood Test Performed&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"170\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"169\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Flexible Sigmoidoscopy Performed&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"173\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"172\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Fecal Immunochemical Test DNA&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"176\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"175\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;CT Colonography Performed&quot;</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"187\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Denominator Exclusion&quot;:\r\n\t</span><span data-ref-id=\"186\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"183\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"180\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"179\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Hospice</span></span><span>.</span><span data-ref-id=\"180\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Has Hospice&quot;</span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"182\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"181\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Malignant Neoplasm Ever&quot;</span></span></span></span><span>\r\n\t\tor </span><span data-ref-id=\"185\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"184\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Total Colectomy Performed&quot;</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"204\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Initial Population&quot;:\r\n\t</span><span data-ref-id=\"203\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"199\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"195\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"188\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Global</span></span><span>.</span><span data-ref-id=\"195\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;CalendarAgeInYearsAt&quot;(</span><span data-ref-id=\"192\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"189\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"192\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ToDate(</span><span data-ref-id=\"191\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"190\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Patient</span></span><span>.</span><span data-ref-id=\"191\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>birthDate</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"194\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>start of </span><span data-ref-id=\"193\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span><span>)</span></span></span><span> in </span><span data-ref-id=\"198\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"196\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\">Interval[50, 75]</span></span></span><span>\r\n\t\t\tand </span><span data-ref-id=\"202\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>exists </span><span data-ref-id=\"201\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"200\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>AdultOutpatientEncounters</span></span><span>.</span><span data-ref-id=\"201\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Qualifying Encounters&quot;</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"14\" style=\"\"><span>define function ToInterval(period </span><span data-ref-id=\"2\" style=\"\"><span>FHIR.Period</span></span><span>):\r\n    </span><span data-ref-id=\"13\" style=\"\"><span data-ref-id=\"13\" style=\"\"><span>if </span><span data-ref-id=\"4\" style=\"\"><span data-ref-id=\"3\" style=\"\"><span>period</span></span><span> is null</span></span><span data-ref-id=\"5\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"12\" style=\"\"><span>Interval[</span><span data-ref-id=\"8\" style=\"\"><span data-ref-id=\"7\" style=\"\"><span data-ref-id=\"6\" style=\"\"><span>period</span></span><span>.</span><span data-ref-id=\"7\" style=\"\"><span>&quot;start&quot;</span></span></span><span>.</span><span data-ref-id=\"8\" style=\"\"><span>value</span></span></span><span>, </span><span data-ref-id=\"11\" style=\"\"><span data-ref-id=\"10\" style=\"\"><span data-ref-id=\"9\" style=\"\"><span>period</span></span><span>.</span><span data-ref-id=\"10\" style=\"\"><span>&quot;end&quot;</span></span></span><span>.</span><span data-ref-id=\"11\" style=\"\"><span>value</span></span></span><span>]</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"27\" style=\"\"><span>define function ToQuantity(quantity </span><span data-ref-id=\"15\" style=\"\"><span>FHIR.Quantity</span></span><span>):\r\n    </span><span data-ref-id=\"26\" style=\"\"><span data-ref-id=\"26\" style=\"\"><span>if </span><span data-ref-id=\"17\" style=\"\"><span data-ref-id=\"16\" style=\"\"><span>quantity</span></span><span> is null</span></span><span data-ref-id=\"18\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"25\" style=\"\"><span>System.Quantity { </span><span><span>value: </span><span data-ref-id=\"21\" style=\"\"><span data-ref-id=\"20\" style=\"\"><span data-ref-id=\"19\" style=\"\"><span>quantity</span></span><span>.</span><span data-ref-id=\"20\" style=\"\"><span>value</span></span></span><span>.</span><span data-ref-id=\"21\" style=\"\"><span>value</span></span></span></span><span>, </span><span><span>unit: </span><span data-ref-id=\"24\" style=\"\"><span data-ref-id=\"23\" style=\"\"><span data-ref-id=\"22\" style=\"\"><span>quantity</span></span><span>.</span><span data-ref-id=\"23\" style=\"\"><span>unit</span></span></span><span>.</span><span data-ref-id=\"24\" style=\"\"><span>value</span></span></span></span><span> }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"59\" style=\"\"><span>define function ToCode(coding </span><span data-ref-id=\"41\" style=\"\"><span>FHIR.Coding</span></span><span>):\r\n    </span><span data-ref-id=\"58\" style=\"\"><span data-ref-id=\"58\" style=\"\"><span>if </span><span data-ref-id=\"43\" style=\"\"><span data-ref-id=\"42\" style=\"\"><span>coding</span></span><span> is null</span></span><span data-ref-id=\"44\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"57\" style=\"\"><span>System.Code {\r\n          </span><span><span>code: </span><span data-ref-id=\"47\" style=\"\"><span data-ref-id=\"46\" style=\"\"><span data-ref-id=\"45\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"46\" style=\"\"><span>code</span></span></span><span>.</span><span data-ref-id=\"47\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>system: </span><span data-ref-id=\"50\" style=\"\"><span data-ref-id=\"49\" style=\"\"><span data-ref-id=\"48\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"49\" style=\"\"><span>system</span></span></span><span>.</span><span data-ref-id=\"50\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>version: </span><span data-ref-id=\"53\" style=\"\"><span data-ref-id=\"52\" style=\"\"><span data-ref-id=\"51\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"52\" style=\"\"><span>version</span></span></span><span>.</span><span data-ref-id=\"53\" style=\"\"><span>value</span></span></span></span><span>,\r\n          </span><span><span>display: </span><span data-ref-id=\"56\" style=\"\"><span data-ref-id=\"55\" style=\"\"><span data-ref-id=\"54\" style=\"\"><span>coding</span></span><span>.</span><span data-ref-id=\"55\" style=\"\"><span>display</span></span></span><span>.</span><span data-ref-id=\"56\" style=\"\"><span>value</span></span></span></span><span>\r\n        }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"75\" style=\"\"><span>define function ToConcept(concept </span><span data-ref-id=\"60\" style=\"\"><span>FHIR.CodeableConcept</span></span><span>):\r\n    </span><span data-ref-id=\"74\" style=\"\"><span data-ref-id=\"74\" style=\"\"><span>if </span><span data-ref-id=\"62\" style=\"\"><span data-ref-id=\"61\" style=\"\"><span>concept</span></span><span> is null</span></span><span data-ref-id=\"63\" style=\"\"> then\r\n        null\r\n    else\r\n        </span><span data-ref-id=\"73\" style=\"\"><span>System.Concept {\r\n            </span><span><span>codes: </span><span data-ref-id=\"69\" style=\"\"><span><span data-ref-id=\"65\" style=\"\"><span data-ref-id=\"64\" style=\"\"><span><span>concept.coding</span></span></span><span> C</span></span></span><span> </span><span data-ref-id=\"68\" style=\"\"><span>return </span><span data-ref-id=\"67\" style=\"\"><span>ToCode(</span><span data-ref-id=\"66\" style=\"\"><span>C</span></span><span>)</span></span></span></span></span><span>,\r\n            </span><span><span>display: </span><span data-ref-id=\"72\" style=\"\"><span data-ref-id=\"71\" style=\"\"><span data-ref-id=\"70\" style=\"\"><span>concept</span></span><span>.</span><span data-ref-id=\"71\" style=\"\"><span>text</span></span></span><span>.</span><span data-ref-id=\"72\" style=\"\"><span>value</span></span></span></span><span>\r\n        }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"79\" style=\"\"><span>define function ToString(value </span><span data-ref-id=\"76\" style=\"\"><span>AccountStatus</span></span><span>): </span><span data-ref-id=\"78\" style=\"\"><span data-ref-id=\"78\" style=\"\"><span data-ref-id=\"77\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"78\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"1075\" style=\"\"><span>define function ToDate(value </span><span data-ref-id=\"1072\" style=\"\"><span>date</span></span><span>): </span><span data-ref-id=\"1074\" style=\"\"><span data-ref-id=\"1074\" style=\"\"><span data-ref-id=\"1073\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"1074\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"1079\" style=\"\"><span>define function ToDateTime(value </span><span data-ref-id=\"1076\" style=\"\"><span>dateTime</span></span><span>): </span><span data-ref-id=\"1078\" style=\"\"><span data-ref-id=\"1078\" style=\"\"><span data-ref-id=\"1077\" style=\"\"><span>value</span></span><span>.</span><span data-ref-id=\"1078\" style=\"\"><span>value</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"72\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;Has Hospice&quot;:\r\n\t</span><span data-ref-id=\"71\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"55\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n    </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"18\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Encounter Inpatient&quot;</span></span><span>]</span></span></span><span> DischargeHospice</span></span></span><span>\r\n\t\t\t</span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"34\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"22\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"20\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"19\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"20\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"21\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;finished&#x27;</span></span></span><span>\r\n\t\t    and </span><span data-ref-id=\"33\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n\t        </span><span data-ref-id=\"33\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"27\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"25\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"24\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"23\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"24\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>hospitalization</span></span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>dischargeDisposition</span></span></span><span> ~ </span><span data-ref-id=\"26\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Discharge to home for hospice care (procedure)&quot;</span></span></span><span>\r\n\t\t\t\t    or </span><span data-ref-id=\"32\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"30\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"28\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>hospitalization</span></span></span><span>.</span><span data-ref-id=\"30\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>dischargeDisposition</span></span></span><span> ~ </span><span data-ref-id=\"31\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Discharge to healthcare facility for hospice care (procedure)&quot;</span></span></span></span><span>\r\n\t    \t)</span></span></span><span>\r\n\t\t\t\tand </span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>DischargeHospice</span></span><span>.</span><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>period</span></span></span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> ends during </span><span data-ref-id=\"37\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n\t)</span></span></span><span>\r\n    or </span><span data-ref-id=\"54\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n      </span><span data-ref-id=\"53\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[ServiceRequest: </span><span><span>&quot;Hospice care ambulatory&quot;</span></span><span>]</span></span></span><span> HospiceOrder</span></span></span><span>\r\n        </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"52\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"47\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospiceOrder</span></span><span>.</span><span data-ref-id=\"45\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>intent</span></span></span><span> &#x3D; </span><span data-ref-id=\"46\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;order&#x27;</span></span></span><span>\r\n            and </span><span data-ref-id=\"51\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"48\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospiceOrder</span></span><span>.</span><span data-ref-id=\"49\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>authoredOn</span></span></span><span> in </span><span data-ref-id=\"50\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n    )</span></span></span></span><span>\r\n    or </span><span data-ref-id=\"70\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>exists </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>(\r\n      </span><span data-ref-id=\"69\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"57\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"56\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Procedure: </span><span><span>&quot;Hospice care ambulatory&quot;</span></span><span>]</span></span></span><span> HospicePerformed</span></span></span><span>\r\n        </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>where </span><span data-ref-id=\"68\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"61\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"58\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospicePerformed</span></span><span>.</span><span data-ref-id=\"59\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>status</span></span></span><span> &#x3D; </span><span data-ref-id=\"60\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;completed&#x27;</span></span></span><span>\r\n          and </span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Global</span></span><span>.</span><span data-ref-id=\"65\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Normalize Interval&quot;(</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"63\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>HospicePerformed</span></span><span>.</span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>performed</span></span></span><span>)</span></span></span><span data-ref-id=\"67\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"> overlaps </span><span data-ref-id=\"66\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&quot;Measurement Period&quot;</span></span></span></span></span></span><span>\r\n    )</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"113\" style=\"\"><span>define function &quot;ToDate&quot;(Value </span><span data-ref-id=\"99\" style=\"\"><span>DateTime</span></span><span>):\r\n\t</span><span data-ref-id=\"112\" style=\"\"><span data-ref-id=\"112\" style=\"\"><span>DateTime(</span><span data-ref-id=\"101\" style=\"\"><span>year from </span><span data-ref-id=\"100\" style=\"\"><span>Value</span></span></span><span>, </span><span data-ref-id=\"103\" style=\"\"><span>month from </span><span data-ref-id=\"102\" style=\"\"><span>Value</span></span></span><span>, </span><span data-ref-id=\"105\" style=\"\"><span>day from </span><span data-ref-id=\"104\" style=\"\"><span>Value</span></span></span><span data-ref-id=\"106\" style=\"\">, 0, 0, 0, 0, </span><span data-ref-id=\"111\" style=\"\"><span>timezoneoffset from </span><span data-ref-id=\"110\" style=\"\"><span>Value</span></span></span><span>)</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"147\" style=\"\"><span>define function &quot;CalendarAgeInYearsAt&quot;(BirthDateTime </span><span data-ref-id=\"140\" style=\"\"><span>DateTime</span></span><span>, AsOf </span><span data-ref-id=\"141\" style=\"\"><span>DateTime</span></span><span>):\r\n\t</span><span data-ref-id=\"146\" style=\"\"><span data-ref-id=\"146\" style=\"\"><span>years between </span><span data-ref-id=\"143\" style=\"\"><span>ToDate(</span><span data-ref-id=\"142\" style=\"\"><span>BirthDateTime</span></span><span>)</span></span><span>and </span><span data-ref-id=\"145\" style=\"\"><span>ToDate(</span><span data-ref-id=\"144\" style=\"\"><span>AsOf</span></span><span>)</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"443\" style=\"\"><span>define function &quot;Normalize Interval&quot;(choice </span><span data-ref-id=\"316\" style=\"\"><span>Choice&lt;</span><span data-ref-id=\"309\" style=\"\"><span>FHIR.dateTime</span></span><span>, </span><span data-ref-id=\"310\" style=\"\"><span>FHIR.Period</span></span><span>, </span><span data-ref-id=\"311\" style=\"\"><span>FHIR.Timing</span></span><span>, </span><span data-ref-id=\"312\" style=\"\"><span>FHIR.instant</span></span><span>, </span><span data-ref-id=\"313\" style=\"\"><span>FHIR.string</span></span><span>, </span><span data-ref-id=\"314\" style=\"\"><span>FHIR.Age</span></span><span>, </span><span data-ref-id=\"315\" style=\"\"><span>FHIR.Range</span></span><span>&gt;</span></span><span>):\r\n  </span><span data-ref-id=\"442\" style=\"\"><span data-ref-id=\"442\" style=\"\"><span>case\r\n\t  </span><span data-ref-id=\"331\" style=\"\"><span>when </span><span data-ref-id=\"319\" style=\"\"><span data-ref-id=\"317\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"318\" style=\"\"><span>FHIR.dateTime</span></span></span><span> then\r\n    \t</span><span data-ref-id=\"330\" style=\"\"><span>Interval[</span><span data-ref-id=\"324\" style=\"\"><span data-ref-id=\"320\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"324\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"323\" style=\"\"><span data-ref-id=\"321\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"322\" style=\"\"><span>FHIR.dateTime</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"329\" style=\"\"><span data-ref-id=\"325\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"329\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"328\" style=\"\"><span data-ref-id=\"326\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"327\" style=\"\"><span>FHIR.dateTime</span></span></span><span>)</span></span></span><span>]</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"340\" style=\"\"><span>when </span><span data-ref-id=\"334\" style=\"\"><span data-ref-id=\"332\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"333\" style=\"\"><span>FHIR.Period</span></span></span><span> then\r\n  \t\t</span><span data-ref-id=\"339\" style=\"\"><span data-ref-id=\"335\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"339\" style=\"\"><span>ToInterval(</span><span data-ref-id=\"338\" style=\"\"><span data-ref-id=\"336\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"337\" style=\"\"><span>FHIR.Period</span></span></span><span>)</span></span></span></span><span>\r\n\t\t</span><span data-ref-id=\"355\" style=\"\"><span>when </span><span data-ref-id=\"343\" style=\"\"><span data-ref-id=\"341\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"342\" style=\"\"><span>FHIR.instant</span></span></span><span> then\r\n\t\t\t</span><span data-ref-id=\"354\" style=\"\"><span>Interval[</span><span data-ref-id=\"348\" style=\"\"><span data-ref-id=\"344\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"348\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"347\" style=\"\"><span data-ref-id=\"345\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"346\" style=\"\"><span>FHIR.instant</span></span></span><span>)</span></span></span><span>, </span><span data-ref-id=\"353\" style=\"\"><span data-ref-id=\"349\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"353\" style=\"\"><span>ToDateTime(</span><span data-ref-id=\"352\" style=\"\"><span data-ref-id=\"350\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"351\" style=\"\"><span>FHIR.instant</span></span></span><span>)</span></span></span><span>]</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"382\" style=\"\"><span>when </span><span data-ref-id=\"358\" style=\"\"><span data-ref-id=\"356\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"357\" style=\"\"><span>FHIR.Age</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"381\" style=\"\"><span>Interval[</span><span data-ref-id=\"368\" style=\"\"><span data-ref-id=\"362\" style=\"\"><span data-ref-id=\"359\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"362\" style=\"\"><span>ToDate(</span><span data-ref-id=\"361\" style=\"\"><span data-ref-id=\"360\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"361\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"367\" style=\"\"><span data-ref-id=\"363\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"367\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"366\" style=\"\"><span data-ref-id=\"364\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"365\" style=\"\"><span>FHIR.Age</span></span></span><span>)</span></span></span></span><span>,\r\n\t\t\t  </span><span data-ref-id=\"380\" style=\"\"><span data-ref-id=\"378\" style=\"\"><span data-ref-id=\"372\" style=\"\"><span data-ref-id=\"369\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"372\" style=\"\"><span>ToDate(</span><span data-ref-id=\"371\" style=\"\"><span data-ref-id=\"370\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"371\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"377\" style=\"\"><span data-ref-id=\"373\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"377\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"376\" style=\"\"><span data-ref-id=\"374\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"375\" style=\"\"><span>FHIR.Age</span></span></span><span>)</span></span></span></span><span> + </span><span data-ref-id=\"379\" style=\"\"><span>1 year</span></span></span><span>)</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"411\" style=\"\"><span>when </span><span data-ref-id=\"385\" style=\"\"><span data-ref-id=\"383\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"384\" style=\"\"><span>FHIR.Range</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"410\" style=\"\"><span>Interval[</span><span data-ref-id=\"396\" style=\"\"><span data-ref-id=\"389\" style=\"\"><span data-ref-id=\"386\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"389\" style=\"\"><span>ToDate(</span><span data-ref-id=\"388\" style=\"\"><span data-ref-id=\"387\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"388\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"395\" style=\"\"><span data-ref-id=\"390\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"395\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"394\" style=\"\"><span data-ref-id=\"393\" style=\"\"><span>(</span><span data-ref-id=\"393\" style=\"\"><span data-ref-id=\"391\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"392\" style=\"\"><span>FHIR.Range</span></span></span><span>)</span></span><span>.</span><span data-ref-id=\"394\" style=\"\"><span>low</span></span></span><span>)</span></span></span></span><span>,\r\n\t\t\t  </span><span data-ref-id=\"409\" style=\"\"><span data-ref-id=\"407\" style=\"\"><span data-ref-id=\"400\" style=\"\"><span data-ref-id=\"397\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"400\" style=\"\"><span>ToDate(</span><span data-ref-id=\"399\" style=\"\"><span data-ref-id=\"398\" style=\"\"><span>Patient</span></span><span>.</span><span data-ref-id=\"399\" style=\"\"><span>birthDate</span></span></span><span>)</span></span></span><span> + </span><span data-ref-id=\"406\" style=\"\"><span data-ref-id=\"401\" style=\"\"><span>FHIRHelpers</span></span><span>.</span><span data-ref-id=\"406\" style=\"\"><span>ToQuantity(</span><span data-ref-id=\"405\" style=\"\"><span data-ref-id=\"404\" style=\"\"><span>(</span><span data-ref-id=\"404\" style=\"\"><span data-ref-id=\"402\" style=\"\"><span>choice</span></span><span> as </span><span data-ref-id=\"403\" style=\"\"><span>FHIR.Range</span></span></span><span>)</span></span><span>.</span><span data-ref-id=\"405\" style=\"\"><span>high</span></span></span><span>)</span></span></span></span><span> + </span><span data-ref-id=\"408\" style=\"\"><span>1 year</span></span></span><span>)</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"424\" style=\"\"><span>when </span><span data-ref-id=\"414\" style=\"\"><span data-ref-id=\"412\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"413\" style=\"\"><span>FHIR.Timing</span></span></span><span> then\r\n\t\t  </span><span data-ref-id=\"423\" style=\"\"><span>Message(</span><span data-ref-id=\"418\" style=\"\"><span data-ref-id=\"415\" style=\"\">null as </span><span data-ref-id=\"417\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"416\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span data-ref-id=\"419\" style=\"\">, true, </span><span data-ref-id=\"420\" style=\"\"><span>&#x27;1&#x27;</span></span><span>, </span><span data-ref-id=\"421\" style=\"\"><span>&#x27;Error&#x27;</span></span><span>, </span><span data-ref-id=\"422\" style=\"\"><span>&#x27;Cannot compute a single interval from a Timing type&#x27;</span></span><span>)</span></span></span><span>\r\n    </span><span data-ref-id=\"437\" style=\"\"><span>when </span><span data-ref-id=\"427\" style=\"\"><span data-ref-id=\"425\" style=\"\"><span>choice</span></span><span> is </span><span data-ref-id=\"426\" style=\"\"><span>FHIR.string</span></span></span><span> then\r\n      </span><span data-ref-id=\"436\" style=\"\"><span>Message(</span><span data-ref-id=\"431\" style=\"\"><span data-ref-id=\"428\" style=\"\">null as </span><span data-ref-id=\"430\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"429\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span data-ref-id=\"432\" style=\"\">, true, </span><span data-ref-id=\"433\" style=\"\"><span>&#x27;1&#x27;</span></span><span>, </span><span data-ref-id=\"434\" style=\"\"><span>&#x27;Error&#x27;</span></span><span>, </span><span data-ref-id=\"435\" style=\"\"><span>&#x27;Cannot compute an interval from a String value&#x27;</span></span><span>)</span></span></span><span>\r\n\t\telse\r\n\t\t\t</span><span data-ref-id=\"441\" style=\"\"><span data-ref-id=\"438\" style=\"\">null as </span><span data-ref-id=\"440\" style=\"\"><span>Interval&lt;</span><span data-ref-id=\"439\" style=\"\"><span>DateTime</span></span><span>&gt;</span></span></span><span>\r\n\tend</span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;Qualifying Encounters&quot;:\r\n\t</span><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"23\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"18\" style=\"\"><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>[Encounter: </span><span><span>&quot;Office Visit&quot;</span></span><span>]</span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"15\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Annual Wellness Visit&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"17\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Preventive Care Services - Established Office Visit, 18 and Up&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"19\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Preventive Care Services-Initial Office Visit, 18 and Up&quot;</span></span><span>]</span></span></span><span>\r\n  \t\tunion </span><span data-ref-id=\"21\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Encounter: </span><span><span>&quot;Home Healthcare Services&quot;</span></span><span>]</span></span></span><span>\r\n  )</span></span><span> ValidEncounter</span></span></span><span>\r\n\t\t</span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ValidEncounter</span></span><span>.</span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>period</span></span></span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"> during </span><span data-ref-id=\"26\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&quot;Measurement Period&quot;</span></span></span><span>\r\n  \t\tand </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"28\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>ValidEncounter</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>status</span></span></span><span>  &#x3D; </span><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;finished&#x27;</span></span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"34\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Ethnicity&quot;:\r\n  </span><span data-ref-id=\"33\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"18\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"17\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(</span><span data-ref-id=\"17\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>flatten </span><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"16\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"8\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"7\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span>Patient.extension</span></span></span><span> Extension</span></span></span><span>\r\n      </span><span data-ref-id=\"12\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"12\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"10\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"9\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"10\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"11\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity&#x27;</span></span></span></span><span>\r\n        </span><span data-ref-id=\"15\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"13\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"14\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>extension</span></span></span></span></span><span>\r\n  )</span></span></span><span>)</span></span><span> E</span></span></span><span>\r\n    </span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"27\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"22\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"19\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"20\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"21\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;ombCategory&#x27;</span></span></span><span>\r\n      or </span><span data-ref-id=\"26\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"23\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"24\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"25\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;detailed&#x27;</span></span></span></span></span><span>\r\n    </span><span data-ref-id=\"32\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"31\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"28\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"29\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>value</span></span></span><span> as </span><span data-ref-id=\"30\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Coding</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"44\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>define &quot;SDE Payer&quot;:\r\n    </span><span data-ref-id=\"43\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span><span data-ref-id=\"36\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"35\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>[Coverage: </span><span><span>type</span></span><span> in </span><span><span>&quot;Payer&quot;</span></span><span>]</span></span></span><span> Payer</span></span></span><span>\r\n      </span><span data-ref-id=\"42\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>return </span><span data-ref-id=\"41\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>{\r\n        </span><span><span>code: </span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"37\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Payer</span></span><span>.</span><span data-ref-id=\"38\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>type</span></span></span></span><span>,\r\n        </span><span><span>period: </span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"39\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Payer</span></span><span>.</span><span data-ref-id=\"40\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>period</span></span></span></span><span>\r\n      }</span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"72\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Race&quot;:\r\n  </span><span data-ref-id=\"71\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"56\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"55\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(</span><span data-ref-id=\"55\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>flatten </span><span data-ref-id=\"54\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>(\r\n    </span><span data-ref-id=\"54\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span data-ref-id=\"46\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"45\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span><span>Patient.extension</span></span></span><span> Extension</span></span></span><span>\r\n      </span><span data-ref-id=\"50\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"50\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"48\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"47\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"48\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"49\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/us/core/StructureDefinition/us-core-race&#x27;</span></span></span></span><span>\r\n        </span><span data-ref-id=\"53\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"52\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"51\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Extension</span></span><span>.</span><span data-ref-id=\"52\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>extension</span></span></span></span></span><span>\r\n  )</span></span></span><span>)</span></span><span> E</span></span></span><span>\r\n    </span><span data-ref-id=\"65\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>where </span><span data-ref-id=\"65\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"60\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"58\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"57\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"58\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"59\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;ombCategory&#x27;</span></span></span><span>\r\n      or </span><span data-ref-id=\"64\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"62\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"61\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"62\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>url</span></span></span><span> &#x3D; </span><span data-ref-id=\"63\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;detailed&#x27;</span></span></span></span></span><span>\r\n    </span><span data-ref-id=\"70\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>return </span><span data-ref-id=\"69\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"67\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"66\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>E</span></span><span>.</span><span data-ref-id=\"67\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>value</span></span></span><span> as </span><span data-ref-id=\"68\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Coding</span></span></span></span></span></span></code>\n</pre><pre style=\"tab-size: 2; border-bottom-width: 4px; line-height: 1.4\">\n<code>\n<span data-ref-id=\"93\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>define &quot;SDE Sex&quot;:\r\n  </span><span data-ref-id=\"92\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>case\r\n    </span><span data-ref-id=\"81\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>when </span><span data-ref-id=\"76\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"74\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span data-ref-id=\"73\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Patient</span></span><span>.</span><span data-ref-id=\"74\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>gender</span></span></span><span> &#x3D; </span><span data-ref-id=\"75\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;male&#x27;</span></span></span><span> then </span><span data-ref-id=\"80\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>Code { </span><span><span>code: </span><span data-ref-id=\"77\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;M&#x27;</span></span></span><span>, </span><span><span>system: </span><span data-ref-id=\"78\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;http://hl7.org/fhir/v3/AdministrativeGender&#x27;</span></span></span><span>, </span><span><span>display: </span><span data-ref-id=\"79\" style=\"background-color:#ccebe0;color:#20744c;border-bottom-color:#20744c;border-bottom-style:solid\"><span>&#x27;Male&#x27;</span></span></span><span> }</span></span></span><span>\r\n    </span><span data-ref-id=\"90\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>when </span><span data-ref-id=\"85\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span data-ref-id=\"82\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Patient</span></span><span>.</span><span data-ref-id=\"83\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>gender</span></span></span><span> &#x3D; </span><span data-ref-id=\"84\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;female&#x27;</span></span></span><span> then </span><span data-ref-id=\"89\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>Code { </span><span><span>code: </span><span data-ref-id=\"86\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;F&#x27;</span></span></span><span>, </span><span><span>system: </span><span data-ref-id=\"87\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;http://hl7.org/fhir/v3/AdministrativeGender&#x27;</span></span></span><span>, </span><span><span>display: </span><span data-ref-id=\"88\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\"><span>&#x27;Female&#x27;</span></span></span><span> }</span></span></span><span data-ref-id=\"91\" style=\"background-color:#edd8d0;color:#a63b12;border-bottom-color:#a63b12;border-bottom-style:double\">\r\n    else null\r\n  end</span></span></span></code>\n</pre></div>"
				},
				"group": [
					{
						"id": "group-1",
						"population": [
							{
								"count": 1,
								"code": {
									"coding": [
										{
											"system": "http://terminology.hl7.org/CodeSystem/measure-population",
											"code": "initial-population",
											"display": "Initial Population"
										}
									]
								}
							},
							{
								"count": 0,
								"code": {
									"coding": [
										{
											"system": "http://terminology.hl7.org/CodeSystem/measure-population",
											"code": "numerator",
											"display": "Numerator"
										}
									]
								}
							},
							{
								"count": 1,
								"code": {
									"coding": [
										{
											"system": "http://terminology.hl7.org/CodeSystem/measure-population",
											"code": "denominator",
											"display": "Denominator"
										}
									]
								}
							},
							{
								"count": 0,
								"code": {
									"coding": [
										{
											"system": "http://terminology.hl7.org/CodeSystem/measure-population",
											"code": "denominator-exclusion",
											"display": "Denominator Exclusion"
										}
									]
								}
							}
						],
						"measureScore": {
							"value": 0
						}
					}
				],
				"evaluatedResource": [
					{
						"reference": "#a40b81f5-9362-4565-ba4b-a00dcac9ea06"
					},
					{
						"reference": "#8f30c066-6a8c-4c0b-9bde-c168d341ddf4"
					},
					{
						"reference": "#c8743501-2b56-437a-b88a-53e349895f8e"
					},
					{
						"reference": "#f73a3cc3-c5eb-479a-b1ab-85a313d97dcb"
					},
					{
						"reference": "Patient/denom-EXM130"
					},
					{
						"reference": "Procedure/denom-EXM130-2"
					},
					{
						"reference": "Encounter/denom-EXM130-1"
					}
				],
				"subject": {
					"reference": "Patient/denom-EXM130"
				}
			}
		},
		{
			"resource": {
				"_id": "61c88b6a041b6740db376bc3",
				"id": "denom-EXM130",
				"birthDate": "1965-01-01",
				"extension": [
					{
						"url": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-race",
						"extension": [
							{
								"url": "ombCategory",
								"valueCoding": {
									"system": "urn:oid:2.16.840.1.113883.6.238",
									"code": "2028-9",
									"display": "Asian"
								}
							}
						]
					},
					{
						"url": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity",
						"extension": [
							{
								"url": "ombCategory",
								"valueCoding": {
									"system": "urn:oid:2.16.840.1.113883.6.238",
									"code": "2135-2",
									"display": "Hispanic or Latino"
								}
							}
						]
					}
				],
				"gender": "male",
				"identifier": [
					{
						"use": "usual",
						"type": {
							"coding": [
								{
									"system": "http://terminology.hl7.org/CodeSystem/v2-0203",
									"code": "MR",
									"display": "Medical Record Number"
								}
							]
						},
						"system": "http://hospital.smarthealthit.org",
						"value": "999999992"
					}
				],
				"meta": {
					"profile": [
						"http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient"
					]
				},
				"name": [
					{
						"family": "Dere",
						"given": [
							"Ben"
						]
					}
				],
				"resourceType": "Patient"
			}
		},
		{
			"resource": {
				"resourceType": "DetectedIssue",
				"id": "c0a9b97c-03e8-4845-9ae8-96a49659ecf3",
				"status": "final",
				"code": {
					"coding": [
						{
							"system": "http://terminology.hl7.org/CodeSystem/detectedissue-category",
							"code": "care-gap",
							"display": "Gap in Care Detected"
						}
					]
				},
				"evidence": [
					{
						"detail": [
							{
								"reference": "#c8e3fc13-593e-4622-b84a-2553b552e095"
							}
						]
					},
					{
						"detail": [
							{
								"reference": "#2784d904-718e-4b8d-ace0-0a2991e4eec1"
							}
						]
					},
					{
						"detail": [
							{
								"reference": "#fe6e429e-24f4-4f20-885c-81f9158838dd"
							}
						]
					},
					{
						"detail": [
							{
								"reference": "#cbf445b2-67e5-4a75-8030-075c22dd9a85"
							}
						]
					},
					{
						"detail": [
							{
								"reference": "#8a29e56f-f708-40e6-87b9-e17fe89b5795"
							}
						]
					}
				],
				"contained": [
					{
						"resourceType": "GuidanceResponse",
						"id": "c8e3fc13-593e-4622-b84a-2553b552e095",
						"dataRequirement": [
							{
								"type": "Procedure",
								"codeFilter": [
									{
										"path": "code",
										"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1020"
									},
									{
										"path": "status",
										"code": [
											{
												"code": "completed",
												"system": "http://hl7.org/fhir/event-status"
											}
										]
									}
								],
								"dateFilter": [
									{
										"path": "performed.end",
										"valuePeriod": {
											"start": "2009-12-31T00:00:00.000Z",
											"end": "2019-12-31T00:00:00.000Z"
										}
									}
								]
							}
						],
						"reasonCode": [
							{
								"coding": [
									{
										"system": "CareGapReasonCodeSystem",
										"code": "DateOutOfRange",
										"display": "Key date was not in the expected range",
										"extension": [
											{
												"url": "ReasonDetail",
												"extension": [
													{
														"url": "reference",
														"valueReference": {
															"reference": "Procedure/denom-EXM130-2"
														}
													},
													{
														"url": "path",
														"valueString": "performed.end"
													}
												]
											}
										]
									}
								]
							}
						],
						"status": "data-required",
						"moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
					},
					{
						"resourceType": "GuidanceResponse",
						"id": "2784d904-718e-4b8d-ace0-0a2991e4eec1",
						"dataRequirement": [
							{
								"type": "Observation",
								"codeFilter": [
									{
										"path": "code",
										"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1011"
									},
									{
										"path": "status",
										"code": [
											{
												"code": "final",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "amended",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "corrected",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "preliminary",
												"system": "http://hl7.org/fhir/observation-status"
											}
										]
									}
								],
								"extension": [
									{
										"url": "http://example.com/dr-value",
										"extension": [
											{
												"url": "dr-value-attribute",
												"valueString": "value"
											},
											{
												"url": "dr-value-filter",
												"valueString": "not null"
											}
										]
									}
								],
								"dateFilter": [
									{
										"path": "effective",
										"valuePeriod": {
											"start": "2019-01-01T00:00:00.000Z",
											"end": "2019-12-31T00:00:00.000Z"
										}
									}
								]
							}
						],
						"reasonCode": [
							{
								"coding": [
									{
										"system": "CareGapReasonCodeSystem",
										"code": "Missing",
										"display": "No Data Element found from Value Set"
									}
								]
							}
						],
						"status": "data-required",
						"moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
					},
					{
						"resourceType": "GuidanceResponse",
						"id": "fe6e429e-24f4-4f20-885c-81f9158838dd",
						"dataRequirement": [
							{
								"type": "Procedure",
								"codeFilter": [
									{
										"path": "code",
										"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1010"
									},
									{
										"path": "status",
										"code": [
											{
												"code": "completed",
												"system": "http://hl7.org/fhir/event-status"
											}
										]
									}
								],
								"dateFilter": [
									{
										"path": "performed.end",
										"valuePeriod": {
											"start": "2014-12-31T00:00:00.000Z",
											"end": "2019-12-31T00:00:00.000Z"
										}
									}
								]
							}
						],
						"reasonCode": [
							{
								"coding": [
									{
										"system": "CareGapReasonCodeSystem",
										"code": "Missing",
										"display": "No Data Element found from Value Set"
									}
								]
							}
						],
						"status": "data-required",
						"moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
					},
					{
						"resourceType": "GuidanceResponse",
						"id": "cbf445b2-67e5-4a75-8030-075c22dd9a85",
						"dataRequirement": [
							{
								"type": "Observation",
								"codeFilter": [
									{
										"path": "code",
										"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1039"
									},
									{
										"path": "status",
										"code": [
											{
												"code": "final",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "amended",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "corrected",
												"system": "http://hl7.org/fhir/observation-status"
											},
											{
												"code": "preliminary",
												"system": "http://hl7.org/fhir/observation-status"
											}
										]
									}
								],
								"extension": [
									{
										"url": "http://example.com/dr-value",
										"extension": [
											{
												"url": "dr-value-attribute",
												"valueString": "value"
											},
											{
												"url": "dr-value-filter",
												"valueString": "not null"
											}
										]
									}
								],
								"dateFilter": [
									{
										"path": "effective.end",
										"valuePeriod": {
											"start": "2016-12-31T00:00:00.000Z",
											"end": "2019-12-31T00:00:00.000Z"
										}
									}
								]
							}
						],
						"reasonCode": [
							{
								"coding": [
									{
										"system": "CareGapReasonCodeSystem",
										"code": "Missing",
										"display": "No Data Element found from Value Set"
									}
								]
							}
						],
						"status": "data-required",
						"moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
					},
					{
						"resourceType": "GuidanceResponse",
						"id": "8a29e56f-f708-40e6-87b9-e17fe89b5795",
						"dataRequirement": [
							{
								"type": "Procedure",
								"codeFilter": [
									{
										"path": "code",
										"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1038"
									},
									{
										"path": "status",
										"code": [
											{
												"code": "completed",
												"system": "http://hl7.org/fhir/event-status"
											}
										]
									}
								],
								"dateFilter": [
									{
										"path": "performed.end",
										"valuePeriod": {
											"start": "2014-12-31T00:00:00.000Z",
											"end": "2019-12-31T00:00:00.000Z"
										}
									}
								]
							}
						],
						"reasonCode": [
							{
								"coding": [
									{
										"system": "CareGapReasonCodeSystem",
										"code": "Missing",
										"display": "No Data Element found from Value Set"
									}
								]
							}
						],
						"status": "data-required",
						"moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
					}
				]
			}
		}
	]
}
```


Check out the [$care-gaps operation spec](https://build.fhir.org/ig/HL7/davinci-deqm/OperationDefinition-care-gaps.html) for more infomration.

# `$data-requirements`

This operation retrieves all the data requirements for a given measure as a FHIR library.

Required parameters include:

- `periodStart`: start of the measurement period
- `periodEnd`: end of the measurement period

## Sending a GET request to $data-requirements

We will now retrieve the data requirements for the EXM130 measure. We will send the following request:

```
GET http://localhost:3000/4_0_1/Measure/measure-EXM130-7.3.000/$data-requirements?periodStart=2019-01-01&periodEnd=2019-12-31
```

The response is:

```json
{
	"resourceType": "Library",
	"type": {
		"coding": [
			{
				"code": "module-definition",
				"system": "http://terminology.hl7.org/CodeSystem/library-type"
			}
		]
	},
	"status": "unknown",
	"dataRequirement": [
		{
			"type": "Coverage",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.114222.4.11.3591"
				}
			]
		},
		{
			"type": "Procedure",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1010"
				}
			]
		},
		{
			"type": "Procedure",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1038"
				}
			]
		},
		{
			"type": "Procedure",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1019"
				}
			]
		},
		{
			"type": "Condition",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1001"
				}
			]
		},
		{
			"type": "Observation",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1011"
				}
			]
		},
		{
			"type": "Observation",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1039"
				}
			]
		},
		{
			"type": "Procedure",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1020"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.666.5.307"
				}
			]
		},
		{
			"type": "ServiceRequest",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113762.1.4.1108.15"
				}
			]
		},
		{
			"type": "Procedure",
			"codeFilter": [
				{
					"path": "code",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113762.1.4.1108.15"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1001"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.526.3.1240"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1025"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1023"
				}
			]
		},
		{
			"type": "Encounter",
			"codeFilter": [
				{
					"path": "type",
					"valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.101.12.1016"
				}
			]
		}
	]
}
````

Check out the [$data-requirements operation spec](https://www.hl7.org/fhir/measure-operation-data-requirements.html) for more information.