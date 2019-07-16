

| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | v1/api/login | allows user to login to app | All Authorized Users |
  
A call to this API Method will allow user to login to app.  
### body(application/json)  
``` json  
{  
    "username":"john",  
    "password":"mango#123",  
    "fcm_token":"cXvWtThfAqQ:APA91bGArfyJAS_RYLCHlwD7I9dwlBuj6eiQlUTR6OPXk6NFQ_GbqSJw2PYOk6vJ5zcyYcFvq8uJoCT_
                 mHmbmeiK44NLhMU48qwkbLCeLmGRWnIchsewDb_fxxp6NkG8YsEb6aAZLAb0"  
}
```
### Note:
* fcm_token is required to register user devices for push notifications. It must be atleast register once.
### response  
``` json  
{  
    "status": true,  
    "data": {  
        "full_name": "John Wick",  
        "phone_number": "",  
        "email": "wickboy@gmail.com",  
        "department": "Administration",  
        "leave_issuer": "Rohin Awale",  
        "image": "http://localhost:8000/static/lms_user/images/photograph.png",  
        "sick_leaves": 7,  
        "annual_leaves": 11,  
        "compensation_leaves": 0,  
        "date_of_birth": "1985-07-11",   
        "joined_date": "2019-07-11",  
        "id": 1  
    },  
    "token": "ff205a24b0b076e3aad51e9043adea5c98a3d4f9"  
}
```