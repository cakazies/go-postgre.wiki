# API Documentation

this section for explain **API** Go Postgres

1. User
   - Login User
   - Register User 
   - Get User
2. Room
   - Get All Rooms
   - Insert Room
   - Get Per Room 
   - Delete Room 

## User - Login User
This endpoint for login user, first hit API, each endpoint must be use Token for authorization

### Endpoint Login User

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|User Login|POST|`/api/user/login`| this endpoint for get token and use each endpoint

### Authorization
this endpoint no auth because for get token. 

### Request 
````javascript
{
	"email":"email_1@gmail.com",
	"password" : "password"
}
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "message": "Login is Success",
        "status": "valid",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJlbWFpbCI6ImVtYWlsXzFAZ21haWwuY29tIiwidGltZV9leHAiOiIyMDIwLTAxLTI4VDIxOjU4OjE4LjQ1NDY4NiswNzowMCJ9.5oq86lryMSxRpmjBswApGR5XIzWtyCyRg8if7XLr-z4"
    }
}
````


## User - Get User
This endpoint get detail user login use Token, will response data user like email, user_id and time_exp

### Endpoint Get User

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Get User|GET|`/api/user`| this endpoint for get detail user login

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
none
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "email": "email_1@gmail.com",
        "time_exp": "2020-01-28T22:09:38.914307+07:00",
        "user_id": 1
    }
}
````

## User - Register User
This endpoint for register new user, new user can login after register

### Endpoint Register User

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Register User|POST|`/api/user/register`| this endpoint for register user

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
{
	"email":"try_email@gmail.com",
	"username":"try_email",
	"password" : "try_password"
}

````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "message": "Account is successfully created ",
        "status": "valid",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMiwiZW1haWwiOiJ0cnlfZW1haWxAZ21haWwuY29tIiwidGltZV9leHAiOiIyMDIwLTAxLTI4VDIzOjI5OjUyLjU0ODA4KzA3OjAwIn0.V0BREhakF9YC0YGhODlNCBa-JcZtI5wjcj_jsHumyxc"
    }
}
````


## Room - Get All Rooms
This endpoint get all data rooms, data will show all data in table rooms, if you running feeder data, you will see in this API data dummy

### Endpoint Get All Rooms

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Get All Rooms|GET|`/api/getrooms?offset=5`| this endpoint for get all data rooms

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
none
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": [
        {
            "rm_id": 5,
            "rm_name": "name-5",
            "rm_place": "place-5",
            "rm_sumpart": 1005,
            "rm_price": 500000,
            "rm_status": 1
        },
        {
            "rm_id": 4,
            "rm_name": "name-4",
            "rm_place": "place-4",
            "rm_sumpart": 1004,
            "rm_price": 400000,
            "rm_status": 1
        },
        {
            "rm_id": 3,
            "rm_name": "name-3",
            "rm_place": "place-3",
            "rm_sumpart": 1003,
            "rm_price": 300000,
            "rm_status": 1
        },
        {
            "rm_id": 2,
            "rm_name": "name-2",
            "rm_place": "place-2",
            "rm_sumpart": 1002,
            "rm_price": 200000,
            "rm_status": 1
        },
        {
            "rm_id": 1,
            "rm_name": "name-1",
            "rm_place": "place-1",
            "rm_sumpart": 1001,
            "rm_price": 100000,
            "rm_status": 1
        }
    ]
}
````



## Rooms - Get Detail Room
This endpoint get detail room and send ID params

### Endpoint Get Detail Room

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Get Detail Room|GET|`/api/getroom/{id}`| this endpoint for get detail room

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
none
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "rm_id": 3,
        "rm_name": "name-3",
        "rm_place": "place-3",
        "rm_sumpart": 1003,
        "rm_price": 300000,
        "rm_status": 1
    }
}
````



## Room - Insert Room
This endpoint for insert new data in table room, this can adjust in request data 

### Endpoint 

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Insert Room|POST|`/api/insertroom`| this endpoint for insert new data room

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
{
	"rm_id" : 20,
	"rm_name" : "try_insert_room",
	"rm_place" : "try_kamboja",
	"rm_sumpart" : 1000,
	"rm_price" : 100000
}
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    }
}
````


## Room - Delete Room
This endpoint for delete room, this is delete not softdelete but, can adjust with change query `delete` to `update`

### Endpoint Get User

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Delete Room|DELETE|`/api/deleteroom/{id}`| this endpoint for delete data in table room

### Authorization
this endpoint using bearer auth, token will get if you login with endpoint `Login User` 

### Request 
````javascript
none
````

### Response 
````javascript
{
    "response": {
        "message": "Success",
        "code": "200"
    },
    "data": {
        "message": "delete success"
    }
}
````
