# User Management API — Developer Quickstart Guide

## 1. Introduction

The User Management API allows developers to integrate user account management capabilities into their applications.

This guide explains how to prepare API requests, authenticate, retrieve user records, create users and update existing user information.

The examples use HTTP requests and JSON payloads.

**Note:** This is a fictional API created for technical-writing portfolio demonstration purposes. It does not connect to a live backend.

## 2. Prerequisites

Before working with the API examples, ensure that you have:

- Basic knowledge of REST APIs and HTTP methods.
- Familiarity with JSON.
- An API client such as Postman or an equivalent HTTP testing tool.
- An understanding that the access-token value shown in the examples is a placeholder. This sample project does not provide a live token or authentication environment.

## 3. API Base URL

All API requests use the following base URL:

`https://api.example.com/v1`

The base URL is followed by the relevant resource endpoint.

For example:

`https://api.example.com/v1/users`

## 4. Authentication

The API specification defines HTTP Bearer authentication using JWT.

Include an access token in the Authorization header of each protected request.

### Example

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

In this fictional sample, `YOUR_ACCESS_TOKEN` is a placeholder. No live authentication provider or token-generation endpoint is included in the project, so the examples cannot be executed against a real service.

**Important:** Never expose real access tokens in publicly accessible code repositories or share them with unauthorised users.

Requests without valid authentication credentials may return:

`401 Unauthorized`

## 5. Making Your First API Request

Start by retrieving a list of users.

### Endpoint

`GET /users`

### Example Request

```http
GET /v1/users?page=1&limit=10 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

### Example Response

**HTTP Status: 200 OK**

```json
{
  "data": [
    {
      "id": 101,
      "name": "Alex Morgan",
      "email": "alex@example.com",
      "status": "active"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "limit": 10,
    "totalRecords": 1,
    "totalPages": 1
  }
}
```

The response contains a collection of user records and pagination information.

## 6. Creating a User

Use the POST method to create a new user record.

### Endpoint

`POST /users`

### Request Headers

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json
```

### Example Request Body

```json
{
  "name": "Priya Sharma",
  "email": "priya@example.com"
}
```

### Example Request

```http
POST /v1/users HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json
```

### Example Response

**HTTP Status: 201 Created**

```json
{
  "id": 103,
  "name": "Priya Sharma",
  "email": "priya@example.com",
  "status": "active"
}
```

The response illustrates the user representation defined for this sample API.

## 7. Updating a User

Use the PATCH method to update selected fields of an existing user record.

### Endpoint

`PATCH /users/{userId}`

Replace `{userId}` with the identifier of the user you want to update.

### Example Request Body

```json
{
  "email": "priya.new@example.com"
}
```

### Example Request

```http
PATCH /v1/users/103 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json
```

### Example Response

**HTTP Status: 200 OK**

```json
{
  "id": 103,
  "name": "Priya Sharma",
  "email": "priya.new@example.com",
  "status": "active"
}
```

Only the supplied field is updated. Other user information remains unchanged, as described by this sample API.

## 8. Deleting a User

Use the DELETE method to delete an existing user record.

### Endpoint

`DELETE /users/{userId}`

### Example Request

```http
DELETE /v1/users/103 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

### Example Response

**HTTP Status: 204 No Content**

The request succeeds without returning a response body.

**Important:** This endpoint represents deletion of a user record, not account deactivation.

## 9. Understanding Common HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 OK | Request completed successfully. |
| 201 Created | A new user record was created. |
| 204 No Content | Request completed successfully without a response body. |
| 400 Bad Request | Request contains invalid information. |
| 401 Unauthorized | Authentication credentials are missing or invalid. |
| 404 Not Found | Requested user record does not exist. |

## 10. Troubleshooting

### Receiving a 401 Unauthorized response

Verify that:

- The Authorization header is included.
- The Bearer prefix is present.
- The access token is valid. In a real implementation, obtain it from the service's authentication provider.

### Receiving a 400 Bad Request response

Check that:

- Required request fields are provided.
- JSON syntax is valid.
- Request headers specify the correct content type.

### Receiving a 404 Not Found response

Verify that the user ID in the request path is correct and that the requested record exists.

## 11. API Documentation Reference

For additional technical details, refer to:

- User Management API Reference.
- OpenAPI 3.0.3 Specification.
- Request and response examples.
- Authentication and error handling documentation.

## 12. Document Information

| Field | Details |
|---|---|
| Document | Developer Quickstart Guide |
| API | User Management API |
| Document Type | Developer Documentation |
| Version | 1.0 |
| Status | Portfolio Demonstration |
| Author | Priyanka Mat |
