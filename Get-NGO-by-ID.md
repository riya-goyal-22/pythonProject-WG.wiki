### NGO by ID
- **GET** `/user/ngo/<ngo_id>`
  - **Description**: NGO details.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/user/ngo/a0659458-4192-494c-a6ea-c114a7aac7c4' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiODcyY2ExYjgtM2E2Yi00NTMwLWE4NmYtN2U3M2NjMzRmNWYyIiwiZW1haWwiOiJsb2NhbGV5ZXMyMkBnbWFpbC5jb20iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzQwODcyODN9.1tQxk2IxiVrZEsH6xwPZvPTBVvwDT5EK9KlE-Tj2Hz4'
    ```

  - **Responses**:
    - **200**: Success.
      - **Response body**:
        ```json
        {
          "data": {
            "address": "random address",
            "details": "can accept money only",
            "email": "Norma.Zieme89@gmail.com",
            "id": "bd1b8d43-e5a5-4ef5-9eae-fdd9432207f2",
            "name": "Austyn_Hane3",
            "phone_no": "469-948-4009"
          },
          "message": "Success",
          "status_code": 200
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

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Internal server error",
          "status_code": 5000
        }
        ```
