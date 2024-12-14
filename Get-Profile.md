### User Profile
- **GET** `/user/profile`
  - **Description**: User profile.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/user/profile' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiODcyY2ExYjgtM2E2Yi00NTMwLWE4NmYtN2U3M2NjMzRmNWYyIiwiZW1haWwiOiJsb2NhbGV5ZXMyMkBnbWFpbC5jb20iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzM5ODc2ODF9.SX8w6AzytAROAd_F7Th30hAvxxr_bM_buPwRgmzCABo'
    ```

  - **Responses**:
    - **200**: User profile displayed.
      - **Response body**:
        ```json
        {
          "data": {
            "address": "paramount,sector-137",
            "email": "localeyes22@gmail.com",
            "id": "872ca1b8-3a6b-4530-a86f-7e73cc34f5f2",
            "name": "admin",
            "phone_no": "9999999999",
            "role": "admin"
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
