# ntn-accounts-sf-jde-sync-sapi

MuleSoft System API that syncs Salesforce Accounts to Oracle JD Edwards (JDE).

It accepts an account payload over HTTP, creates the address book customer in JDE through a SOAP business service and, for new customers, writes the JDE address number back to the Salesforce Account.

The Maven artifact and RAML are named `ntn-jde-sync-sapi`.

## Contents

- [How it works](#how-it-works)
- [API](#api)
- [Project layout](#project-layout)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Run, test and package](#run-test-and-package)
- [Error handling](#error-handling)
- [Known issues](#known-issues)

## How it works

```mermaid
flowchart TD
    A[POST /api/accounts] --> B[Build SOAP request<br/>dwl/bssv-payload.dwl]
    B --> C[JDE service<br/>createAdressbookCustomer]
    C -- error --> E[Send alert email<br/>via Outlook 365]
    C --> D{jdeAddressNumber<br/>in request?}
    D -- yes --> F[Return SOAP ack<br/>true if outMessage = Success]
    D -- no --> G[Query JDE table F4780<br/>for the new AN8]
    G --> H[Return SOAP ack true]
    G -. async .-> I[Update Salesforce Account]
```

For a new customer, the Salesforce Account is updated with:

| Salesforce field | Value |
| --- | --- |
| `Id` | `id` from the request |
| `NBCC_JDE__c` | `AXAN8` returned by the query (empty if none) |
| `JDE_AddressNumber__c` | `90000000 + AXAN8` (null if none) |

### Systems used

| System | Purpose | Connector |
| --- | --- | --- |
| JDE business service (`SalesForceProcessManager`) | Create the address book customer | Web Service Consumer |
| JDE Oracle database | Look up the address number | Database (`ojdbc11`) |
| Salesforce | Update the Account | Salesforce, OAuth 2.0 client credentials |
| Outlook 365 (Microsoft Graph) | Error notification emails | Outlook 365, OAuth 2.0 client credentials |

## API

The listener serves `/api/*`. The specification is in [ntn-jde-sync-sapi.raml](src/main/resources/api/ntn-jde-sync-sapi.raml).

### `POST /api/accounts`

- Request: `application/json`
- Response: a SOAP `notificationsResponse` envelope (XML) with an `Ack` value of `true` or `false`

Example request (shortened; see the [full example](src/main/resources/api/examples/request/post-new-account.json)):

```json
{
  "id": "001VC00000HKSKxYAP",
  "alphaName": "TEST  MULEDEV ACCOUNT",
  "nbcaMarket": "30",
  "region": "EAS",
  "shippingStreet": ["1600 Bishop Ct.", "Corporate Office"],
  "shippingCity": "LUNENBURG",
  "shippingStateCode": "NS",
  "shippingPostalCode": "B0J 2C0",
  "billToNumber": "291880",
  "parentNumber": "293660"
}
```

```bash
curl -X POST http://localhost:8081/api/accounts \
  -H "Content-Type: application/json" \
  -d @src/main/resources/api/examples/request/post-new-account.json
```

This calls the real backends configured for the environment. The example request includes a `jdeAddressNumber`, so it takes the path that does not write back to Salesforce.

### Field mapping to JDE

| Request field | JDE service field |
| --- | --- |
| `id` | `ANS` |
| `nbcaMarket`, `region`, `custTypeCode` | `AC01`, `AC02`, `AC03` |
| `ntnSalesRep`, `customerServiceCoordinatorCode`, `engineer` | `AC04`, `AC05`, `AC06` |
| `ntnMarketCode`, `ntnCustomerGroup`, `ntnGlobalMarket` | `AC08`, `AC10`, `AC12` |
| `shippingStreet[0..3]` | `ADD1`–`ADD4` |
| `shippingCity`, `shippingStateCode`, `shippingPostalCode`, `shippingCountryCode` | `CTY1`, `ADDS`, `ADDZ`, `CTR` |
| `alphaName` | `ALPH` |
| `jdeAddressNumber`, `billToNumber`, `parentNumber` | `SHAN`, `AN8`, `PA8` |
| `searchType`, `billingAddressType`, `customerPriceGroup40PC` | `AT1`, `BADT`, `CPGP` |
| `dunsNumber`, `fax`, `phone` | `DUNS`, `fax`, `phone` |
| `ntnCompanyName` | `SIC` |

`jdeAddressNumber`, `billToNumber` and `parentNumber` are converted before they are sent:

| Input value | Value sent |
| --- | --- |
| Up to 90000000 | Unchanged |
| 90000001 to 900000000 | Input minus 90000000 |
| Above 900000000 | Input minus 900000000 |

## Project layout

```text
src/main/mule/
  ntn-jde-sync-sapi.xml    HTTP listener and APIkit router
  accounts-impl-flow.xml   Account sync and email notification sub-flows
  global-config.xml        Connector and property configuration
src/main/resources/
  api/                     RAML specification and examples
  dwl/                     SOAP request mapping
  properties/              Per-environment configuration
  wsdl/                    JDE service WSDL
src/test/munit/            MUnit tests
pom.xml                    Build and dependencies
```

## Prerequisites

- Java 17
- Maven
- Mule Enterprise runtime 4.9.x (the build targets 4.9.1), for example through Anypoint Studio
- Access to the MuleSoft Maven repositories, with credentials in your Maven `settings.xml`
- Network access to the JDE service and database, Salesforce and Microsoft Graph

## Configuration

Two values must be supplied as system properties at startup:

| Property | Description |
| --- | --- |
| `mule.env` | Environment name: `local`, `dev`, `qa`, `uat` or `prod` |
| `secure.key` | Key that decrypts the secure properties (Blowfish) |

In Anypoint Studio, add them to the run configuration's VM arguments:

```text
-M-Dmule.env=dev -M-Dsecure.key=<key>
```

Configuration files are in `src/main/resources/properties/`:

| File | Contents |
| --- | --- |
| `config-common.yaml` | Values shared by all environments |
| `config-<env>.yaml` | Hosts, ports, URLs, query and notification recipients |
| `config-secure-<env>.yaml` | Encrypted credentials, written as `![...]` |

Never commit the secure key or an unencrypted credential.

### Environment status

Based on the files in this repository, `prod` is the only environment that defines the Salesforce OAuth client credentials settings the current code needs.

| Environment | Missing or incomplete |
| --- | --- |
| `prod` | None found |
| `dev` | `sf.tokenEndpoint`, `sf.oauth.consumerKey`, `sf.oauth.consumerSecret` |
| `uat` | The Salesforce settings above; `db.query` also needs correcting (see [Known issues](#known-issues)) |
| `local` | The Salesforce settings, `db.query`, `outlook.*`, `objectstore.*` |
| `qa` | The Salesforce settings, `db.svc`, `db.query`, `wsdl.*`, `smtp.*`, `app.*`, database and SMTP users |

The listener port is `8083` for `local` and `8081` for the others.

## Run, test and package

To run the application, import the project into Anypoint Studio and run it as a Mule application with the VM arguments above.

Run the MUnit tests (a coverage report is generated in HTML):

```bash
mvn clean test -Dmule.env=dev -Dsecure.key=<key>
```

Build the deployable JAR into `target/`:

```bash
mvn clean package -Dmule.env=dev -Dsecure.key=<key>
```

The tests were not run while writing this document, so check that these commands work in your setup.

## Error handling

Errors from the JDE service call are handled inside the sync sub-flow:

1. The HTTP status is set to `400`.
2. An alert email with the application name, error type, Salesforce ID and description is sent to the addresses in `smtp.to`.

For errors such as SOAP faults and bad requests, the response body is still a SOAP envelope with `Ack` set to `true`. For connectivity and timeout errors, it is the error description.

Database and Salesforce errors have no custom handler and send no email. The Salesforce update runs asynchronously, so its failure does not change the response.

## Known issues

- **UAT query does not match the flow.** `db.query` in `config-uat.yaml` expects `:AN8` and selects `AXDC`, but the flow passes `ID` and reads `AXAN8`.
- **Failures can be acknowledged as success.** SOAP faults return `Ack: true` (with status `400`). The new-customer path also returns `true` when the query finds no record.
- **Unreachable branch.** The condition `sizeOf(payload) < 0` is never true.
- **RAML and implementation differ.** `/health`, `/accounts/accountlist` and `/accounts/accountdetails` are declared but have no flows. The `clientId` and `clientSecret` headers in the RAML are not checked by the application.
- **No TLS on the listener.** The properties are named `https.*`, but the listener is plain HTTP, so TLS and authentication must be provided in front of it.
- **Credentials in source control.** The web service username and password are hard-coded in `global-config.xml`, and `db.password` in `config-secure-qa.yaml` is not encrypted. Rotate both and move them to encrypted properties.
- **Payloads are logged** at `INFO` level, including customer data.
- **Version mismatch.** `pom.xml` is at `1.1.0-rc14`; `mule-artifact.json` says `1.1.0-rc13`.
