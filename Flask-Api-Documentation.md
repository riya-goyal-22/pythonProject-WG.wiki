# NGO Management API Documentation

## Overview
A restful API that allows users to interact with NGO Management system

### Base URL
`http://127.0.0.1:5000`

### Tags
- **Users**: Operations related to user.
- **Admin**: Operations related to admin.

## API Endpoints

## User

 - [User Signup](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Signup)
   - **POST** `/user/signup`

 - [User Login](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Login)
   - **POST** `/user/login`

 - [View Profile](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Get-Profile)
   - **GET** `/user/profile`

 - [View all NGOs](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Get-all-NGOs)
   - **GET** `/user/ngo/all`

 - [View NGO by id](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Get-NGO-by-ID)
   - **GET** `/user/ngo/<ngo_id>`

## Admin

 - [Add NGO](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Create-NGO)
   - **POST** `/admin/ngo`

 - [Update NGO](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Update-NGO)
   - **PUT** `/admin/ngo/<ngo_id>`

 - [Delete NGOs](https://github.com/riya-goyal-22/pythonProject-WG/wiki/Delete-NGO-by-ID)
   - **DELETE** `/admin/ngo/<ngo_id>`

## Custom Error codes


 - **4000**: MISSING_REQUEST_BODY
 - **4001**: MISSING_REQUIRED_FIELDS
 - **4002**: INVALID_REQUEST_BODY_FORMAT
 - **4003**: VALIDATION_FAILURE
 - **4004**: ID_NOT_EXIST

 - **4100**: INVALID_CREDENTIALS
 - **4101**: INVALID_ACCESS
 - **4102**: TOKEN_EXPIRED
 - **4103**: TOKEN_INVALID
 - **4104**: TOKEN_MISSING

 - **5000**: DB_ERROR
 - **5001**: UNEXPECTED_ERROR

