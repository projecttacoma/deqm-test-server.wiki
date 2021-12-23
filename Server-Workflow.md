1) **Receiving Server** receives `Parameters`, `X-Provenance` and `authorization token` from **Client**
2) **Receiving Server** verifies user authorization with **Auth server** using `authorization token`
* Creates `AuditEvent` with record of success/failure of authorization
3) **Receiving Server** sends credentials to **Program Server**, to verify that user may submit AND is authorized to submit on behalf of an `Organization`
* (TODO More detail on this handshake) 
* Creates `AuditEvent` with record of success/failure of program authorization 
4) On Success, **Receiving Server** extracts data from `Parameters.parameter` `resource` and persists into database for the `Organization` that was authorized in Step #9
* Creates`Provenance` resource, linked to all resources that were persisted
* Creates `AuditEvent` resource, linked to all resources that were persisted
5) **Receiving Server** returns `200 Success` to the **Client**, along with `X-Provenance` header in response using `Provenance` resource created in Step #10
