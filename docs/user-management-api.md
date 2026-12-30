
# User Management API

## 1. Overview

The User Management API allows applications to manage user information through a set of RESTful endpoints.

Developers can use this API to retrieve user records, create new users, update existing user information, and delete user records.

## 2. Base URL

All API requests should use the following base URL:

`https://api.example.com/v1`

**Note:** This is a fictional API URL created for this portfolio project.

## 3. Authentication

The API uses Bearer Token authentication.

Include the access token in the `Authorization` header of each request.

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Requests without a valid access token may receive an HTTP `401 Unauthorized` response.

## 4. API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | Retrieve all users |
| GET | `/users/{userId}` | Retrieve a specific user |
| POST | `/users` | Create a new user |
| PATCH | `/users/{userId}` | Update an existing user |
| DELETE | `/users/{userId}` | Delete a user |

## 5. Retrieve All Users

Retrieves a list of users registered in the system.

**HTTP Method:** `GET`

**Endpoint:** `/users`

### Example Request

```http
GET /v1/users HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

### Example Response

**Status Code:** `200 OK`

```json
{
  "data": [
    {
      "id": 101,
      "name": "Alex Morgan",
      "email": "alex@example.com",
      "status": "active"
    },
    {
      "id": 102,
      "name": "Sam Taylor",
      "email": "sam@example.com",
      "status": "active"
    }
  ]
}
```

## 6. Error Responses

| Status Code | Description |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource Not Found |
| 500 | Internal Server Error |

## 7. Notes

- All request and response bodies use JSON.
- Authentication is required for protected endpoints.
- The examples in this document are illustrative and do not represent a live API implementation.
