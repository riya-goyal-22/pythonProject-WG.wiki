### Create NGO
- **POST** `/admin/ngo`
  - **Description**: Create a new NGO.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/admin/ngo' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiODcyY2ExYjgtM2E2Yi00NTMwLWE4NmYtN2U3M2NjMzRmNWYyIiwiZW1haWwiOiJsb2NhbGV5ZXMyMkBnbWFpbC5jb20iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzQxOTQwMTd9.a81iMmnM3552iFi9NSZT6IhYwqfBK8E3CPd-3QvIbXg' \
    --data-raw '{
        "email":"Dasia.Kerluke7@yahoo.com",
        "phone_no":"910-604-8849",
        "address":"random address",
        "details":"can accept money as well as donatable items",
        "name":"Harley_Purdy6"
    }'
    ```

  - **Responses**:
    - **201**: Success.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Success",
          "status_code": 201
        }
        ```

    - **401**: Unauthorized.
      - Unauthorized occurs in case of token expiration or token invalidation.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Token expired - Please renew your token.",
          "status_code": 4102
        }
        ```

    - **400**: Bad Request.
      - Bad request occurs in case of validation failure.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Invalid request body format",
          "status_code": 4002
        }
        ```

        ```json
        {
          "data": null,
          "message": "Invalid email id",
          "status_code": 4003
        }
        ```

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Internal server error",
          "status_code": 5000
        }
        ```
