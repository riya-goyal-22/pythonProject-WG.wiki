### Update NGO
- **POST** `/admin/ngo/<ngo_id>`
  - **Description**: Update NGO by ID.

  - **Request cURL**:
    ```bash
    curl --location --request PUT 'http://127.0.0.1:5000/admin/ngo/a0659458-4192-494c-a6ea-c114a7aac7c4' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiODcyY2ExYjgtM2E2Yi00NTMwLWE4NmYtN2U3M2NjMzRmNWYyIiwiZW1haWwiOiJsb2NhbGV5ZXMyMkBnbWFpbC5jb20iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzQwODcyODN9.1tQxk2IxiVrZEsH6xwPZvPTBVvwDT5EK9KlE-Tj2Hz4' \
    --data-raw '{
        "email":"Keon95@yahoo.com",
        "phone_no":"535-426-2235",
        "address":"random address",
        "details":"can accept money only",
        "name":"Clyde_Osinski85"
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
