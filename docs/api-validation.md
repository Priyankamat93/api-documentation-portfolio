
# User Management API — Validation Guide

## 1. Overview

This document describes the validation process followed for the User Management API OpenAPI specification.

The specification was created using OpenAPI 3.0.3 and validated using Swagger Editor to check its structure, syntax, endpoint definitions, schemas, and response configurations.

## 2. Validation Tool

**Tool:** Swagger Editor

**Specification Version:** OpenAPI 3.0.3

**Source File:** `openapi/user-management.yaml`

Swagger Editor was used to review the YAML specification and render the API documentation in an interactive interface.

## 3. Validation Scope

The following elements were reviewed during validation:

- OpenAPI version declaration.
- YAML syntax and indentation.
- API metadata and server configuration.
- HTTP methods and endpoint definitions.
- Path and query parameters.
- Request body definitions.
- Request and response schemas.
- Bearer token authentication.
- HTTP response codes.
- Reusable schema references.

## 4. Validation Process

The following steps were performed:

1. Opened Swagger Editor.
2. Loaded the User Management API OpenAPI YAML specification.
3. Reviewed the specification structure and endpoint definitions.
4. Identified and investigated a validation issue involving incorrectly structured response definitions.
5. Corrected the response structure and indentation.
6. Standardised error-response definitions using a reusable `ErrorResponse` schema.
7. Reloaded the corrected specification in Swagger Editor.
8. Reviewed the rendered API documentation and endpoint definitions.

## 5. Validation Results

The corrected specification rendered successfully in Swagger Editor.

The following endpoints were displayed:

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | Retrieve all users |
| POST | `/users` | Create a user |
| GET | `/users/{userId}` | Retrieve a specific user |
| PATCH | `/users/{userId}` | Update an existing user |
| DELETE | `/users/{userId}` | Delete a user |

The following components were also reviewed:

- User schema
- CreateUserRequest schema
- UpdateUserRequest schema
- ErrorResponse schema
- BearerAuth security scheme

## 6. Issues Identified and Resolved

During validation, an issue was identified with the structure of certain HTTP response definitions.

Some response codes were incorrectly positioned within the specification, causing Swagger Editor to report an invalid object structure.

The issue was resolved by:

- Correcting YAML indentation.
- Ensuring response codes were nested under their respective `responses` objects.
- Standardising error-response definitions.
- Referencing the reusable `ErrorResponse` schema.

## 7. Validation Limitations

Swagger Editor validation confirms the structural and specification-level correctness of the OpenAPI document.

It does not verify actual API behaviour, database connectivity, authentication against a live service, or real HTTP responses.

The User Management API is a fictional portfolio project and is not connected to a live backend.

## 8. Conclusion

The validation process helped ensure that the User Management API specification was consistently structured and could be rendered in Swagger Editor.

This exercise demonstrates practical experience with OpenAPI specifications, API documentation standards, YAML troubleshooting, reusable schemas, and documentation validation workflows.
