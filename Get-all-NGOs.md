### List of NGOs
- **GET** `/user/ngo/all`
  - **Description**: Registered NGOs' list.

  - **Request cURL**:
    ```bash
    curl --location 'http://127.0.0.1:5000/user/ngo/all' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiYWY4NDFkZGQtN2Q2My00Zjc0LTkyMTAtZDY0ZmMxM2RiMzZhIiwiZW1haWwiOiJyaXlhZ295YWw5MzhAZ21haWwuY29tIiwicm9sZSI6ImRvbm9yIiwiZXhwIjoxNzMzOTkwOTQ0fQ.VKYxG-dRHk-apqPWPigw3fTdiAnauwLAKs7bdqOAfb8'
    ```

  - **Responses**:
    - **200**: Success.
      - **Response body**:
        ```json
        {
          "data": [
            {
              "address": "random address",
              "details": "can accept money only",
              "email": "ngo@gmail.com",
              "id": "17d62f81-2631-4124-97df-c73828a88b6f",
              "name": "NGO11",
              "phone_no": "9999999999"
            },
            {
              "address": "random address",
              "details": "can accept money as well as donatable items",
              "email": "ngo1@gmail.com",
              "id": "1baa5007-bdf2-4f92-8e1e-9fd30b9343a5",
              "name": "NGO2",
              "phone_no": "9999999999"
            }
          ],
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
