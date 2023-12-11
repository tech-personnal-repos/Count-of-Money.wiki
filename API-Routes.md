# Users Management

## POST /users/register

Required parameters (all mandatory):
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
}
```
Possible responses:
```json
{
  "status": 201,
  "message": "ok"
}
```
```json
{
  "status": 400,
  "message": "Invalid format"
}
```
```json
{
  "status": 409,
  "message": "Email address is already in use"
}
```

## POST /users/login

Required parameters (all mandatory):
```json
{
  "email": "string",
  "password": "string"
}
```
Possible responses:
```json
{
  "status": 200,
  "message": "ok"
}
```
```json
{
  "status": 401,
  "message": "Invalid credentials"
}
```
## GET /users/auth/{provider}

**provider**: facebook, twitter, google

**TODO**: there may, probably, for sure, something to add there such as parameters and responses :)

## **GET** /users/auth/{provider}/callback

**provider**: facebook, twitter, google

**TODO**: user should be logged in there, he probably has a token to send and then we have its information with this route

## POST /users/logout

No parameters are required. The route will delete your session if you're logged in.

Possible responses:
```json
{
  "status": 200,
  "message": "ok"
}
```
```json
{
  "status": 401,
  "message": "You're not logged in"
}
```

## GET /users/profile

It's self getter information, no parameters required.

Possible responses:
```json
{
  "status": 200,
  "message": {}
}
```
```json
{
  "status": 401,
  "message": "You must be logged in"
}
```
On success, the message contains the user information

## PUT /users/profile

Request parameters (they are optional):
```json
{
  "email": "new_email",
  "username": "new_username",
  "password": "new_password"
}
```

Possible responses:
```json
{
  "status": 200,
  "message": {}
}
```
```json
{
  "status": 400,
  "message": "You must edit at least one value"
}
```
```json
{
  "status": 401,
  "message": "You must be logged in"
}
```
On success, the message contains the updated user information
