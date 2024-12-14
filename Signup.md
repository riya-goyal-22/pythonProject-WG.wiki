### User Signup
- **POST** `/user/signup`
  - **Description**: Create a new user account.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/user/signup' \
    --header 'Content-Type: application/json' \
    --data-raw '{
      "name": "riya",
      "address": "paramount, sector-137",
      "phone_no": "9999999999",
      "password": "Pass@1234",
      "email": "riyagoyal938@gmail.com"
    }'
    ```

  - **Responses**:
    - **201**: User created successfully.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Success",
          "status_code": 201
        }
        ```

    - **422**: Unprocessable entity.
      - Bad Request occurs in case of validation failure or invalid request body.
      - **Response bodies**:
        ```json
        {
          "data": null,
          "message": "User with email riyagoyal938@gmail.com already exists",
          "status_code": 4003
        }
        ```

        ```json
        {
          "data": null,
          "message": "Password not strong",
          "status_code": 4003
        }
        ```

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Internal Server error",
          "status_code": 5000,
        }
        ```
