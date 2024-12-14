### Delete NGO
- **DELETE** `/admin/ngo/<ngo_id>`
  - **Description**: Delete NGO by ID.

  - **Request cURL**:
    ```bash
    curl --location --request DELETE 'http://127.0.0.1:5000/admin/ngo/a0659458-4192-494c-a6ea-c114a7aac7c4' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiODcyY2ExYjgtM2E2Yi00NTMwLWE4NmYtN2U3M2NjMzRmNWYyIiwiZW1haWwiOiJsb2NhbGV5ZXMyMkBnbWFpbC5jb20iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzQwODcyODN9.1tQxk2IxiVrZEsH6xwPZvPTBVvwDT5EK9KlE-Tj2Hz4'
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

    - **404**: Not Found.
      - Not Found occurs in case the ID does not exist.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Ngo Id does not exist",
          "status_code": 4004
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
