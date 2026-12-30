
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

Retrieves a paginated list of users registered in the system.

**HTTP Method:** `GET`

**Endpoint:** `/users`

### Query Parameters

The following query parameters can be used to control pagination.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| page | Integer | No | 1 | Page number to retrieve. Minimum value is 1. |
| limit | Integer | No | 10 | Maximum number of users to return. Minimum value is 1 and maximum value is 100. |

### Example Request

The following example retrieves the second page of users, with up to 25 records per page.

```http
GET /v1/users?page=2&limit=25 HTTP/1.1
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
      "id": 126,
      "name": "Alex Morgan",
      "email": "alex@example.com",
      "status": "active"
    },
    {
      "id": 127,
      "name": "Sam Taylor",
      "email": "sam@example.com",
      "status": "active"
    }
  ],
  "pagination": {
    "currentPage": 2,
    "limit": 25,
    "totalRecords": 50,
    "totalPages": 2
  }
}
```

### Response Fields

| Field | Type | Description |
|---|---|---|
| data | Array | Contains the user records returned by the API. |
| pagination | Object | Contains pagination information. |
| currentPage | Integer | Current page number. |
| limit | Integer | Maximum number of records requested per page. |
| totalRecords | Integer | Total number of user records available. |
| totalPages | Integer | Total number of pages available. |

### Error Responses

| Status Code | Description |
|---|---|
| 400 | Invalid pagination parameters. |
| 401 | Unauthorized. |


## 7. Notes

- All request and response bodies use JSON.
- Authentication is required for protected endpoints.
- The examples in this document are illustrative and do not represent a live API implementation.
