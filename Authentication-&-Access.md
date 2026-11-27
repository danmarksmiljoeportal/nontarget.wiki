## Overview

The Non-target API is protected by **Danmarks Miljøportal's Identity Provider (IDP)** using **OAuth2 / OpenID Connect**. Every call that creates, updates or deletes data needs a valid **JWT access token** in the `Authorization` header:

```
Authorization: Bearer <access_token>
```

Read-only calls on **public** cases work without a token. Non-public cases, and all write operations, require a token.

For system-to-system integrations (scripts, pipelines, lab systems), use the **OAuth2 Client Credentials** flow, described below.

## Getting access (Client Credentials)

Client Credentials consist of a **ClientId** and a **ClientSecret**. They work like a username and password for a system, and are issued per organisation and per environment.

To get a Client Credentials connection, send an email to **[support@miljoeportal.dk](mailto:support@miljoeportal.dk)** with:

| Information | Example |
|---|---|
| Organisation name and **CVR number** | Example Lab A/S, DK12345678 |
| Environment(s) | Test and/or Production |
| Role(s) needed | Data Owner and/or Data Contributor (see below) |
| Technical contact | Name, email and phone |
| Short description of the integration | *"Upload of LC-HRMS raw data from our lab system"* |

DMP will send you a **ClientId** and **ClientSecret** for each environment you requested. Store the secret securely (e.g. a key vault) and never commit it to source control.

## Roles and CVR in the token

The token carries two things the API uses for access control:

- **CVR number** of your organisation, in the `vat` claim. It decides which cases you own or contribute to.
- **Roles**, in the `role` claim. The claim appears once for each role the client has, so a token can contain several `role` claims.

| `role` claim value | Role |
|---|---|
| `miljoe_nontarget_owner` | Data Owner |
| `miljoe_nontarget_contrib` | Data Contributor |
| `miljoe_nontarget_admin` | Administrator (granted by DMP only) |

What each role allows, and how ownership and contributors work, is described in [User Management (Overview)](User-Management-(Overview)).

## Environments

Client Credentials issued for one environment cannot be used with the other.

| Environment | API | Swagger | Token endpoint |
|---|---|---|---|
| Test | `https://non-target.test.miljoeportal.dk/api` | [Swagger (test)](https://non-target.test.miljoeportal.dk/api/swagger) | `https://log-in.test.miljoeportal.dk/runtime/oauth2/token.idp` |
| Production | `https://non-target.miljoeportal.dk/api` | [Swagger (prod)](https://non-target.miljoeportal.dk/api/swagger) | `https://log-in.miljoeportal.dk/runtime/oauth2/token.idp` |

The OpenID configuration (all IDP endpoints) is published at `https://log-in[.test].miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration`.

## Getting an access token

Send a `POST` to the token endpoint with `grant_type=client_credentials`:

```bash
curl -X POST "https://log-in.test.miljoeportal.dk/runtime/oauth2/token.idp" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=<your ClientId>" \
  -d "client_secret=<your ClientSecret>"
```

Response:

```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "bearer",
  "expires_in": 300
}
```

Use the `access_token` as a Bearer token on every API call. When it expires (`expires_in` seconds), request a new one the same way.

### Verify your token

The access token is a JWT. Decode it (for example at [jwt.io](https://jwt.io), or with any JWT library) and check the claims in the payload:

```json
{
  "aud": "...",
  "vat": "DK12345678",
  "role": [ "miljoe_nontarget_owner", "miljoe_nontarget_contrib" ],
  ...
}
```

If `vat` is not your CVR number, or `role` does not contain the role(s) you need, contact [support@miljoeportal.dk](mailto:support@miljoeportal.dk).

## Errors

| Status | Meaning |
|---|---|
| `401 Unauthorized` | No token, an expired token, or a token from the wrong IDP/environment. |
| `403 Forbidden` | The token is valid but does not have the role required by the endpoint. |
| `400 Bad Request` | The request was rejected by validation, including when your CVR is not the owner or a contributor of the case. The response body contains a `message` explaining why. |

Error responses contain a `correlationId`. Include it when you contact [support@miljoeportal.dk](mailto:support@miljoeportal.dk) about a failed call.
