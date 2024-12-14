### User Login
- **POST** `/user/login`
  - **Description**: Login user.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/user/login' \
    --header 'Content-Type: application/json' \
    --data-raw '{
      "email": "riyagoyal938@gmail.com",
      "password": "Pass@1234"
    }'
    ```

  - **Responses**:
    - **200**: User login successfully.
      - **Response body**:
        ```json
        {
          "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiYWY4NDFkZGQtN2Q2My00Zjc0LTkyMTAtZDY0ZmMxM2RiMzZhIiwiZW1haWwiOiJyaXlhZ295YWw5MzhAZ21haWwuY29tIiwicm9sZSI6ImRvbm9yIiwiZXhwIjoxNzMzOTkwOTQ0fQ.VKYxG-dRHk-apqPWPigw3fTdiAnauwLAKs7bdqOAfb8",
          "message": "Success",
          "status_code": 200
        }
        ```

    - **422**: Unprocessable entity.
      - Bad Request occurs in case of validation failure or invalid request body.
      - **Response bodies**:
        ```json
        {
          "data": null,
          "message": "Missing required fields",
          "status_code": 4001
        }
        ```

        ```json
        {
          "data": null,
          "message": "Invalid Email Id",
          "status_code": 4003
        }
        ```

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "data": null,
          "message": "Internal Server error",
          "status_code": 5000
        }
        ```
