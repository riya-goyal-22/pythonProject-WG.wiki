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

 - [View NGO by id]
   - **GET** `/user/ngo/<ngo_id>`

## Admin

 - [Add NGO]
   - **POST** `/admin/ngo`

 - [Update NGO]
   - **PUT** `/admin/ngo/<ngo_id>`

 - [View all NGOs]
   - **DELETE** `/admin/ngo/<ngo_id>`
