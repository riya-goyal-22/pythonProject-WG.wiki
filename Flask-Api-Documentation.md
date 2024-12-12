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

 - [User Signup]
   - **POST** `/user/signup`

 - [User Login]
   - **POST** `/user/login`

 - [View Profile]
   - **GET** `/user/profile`

 - [View all NGOs]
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
