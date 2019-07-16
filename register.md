| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/register | allows admin/HOD to register user | Only admin/HOD |

A call to this API Method will allow admin/HOD to register new user
### body(application/json)
``` json
{  
    "first_name":"Jane",
    "last_name":"Doe",
    "username":"jane",
    "password":"apple#123",
    "email":"janedoe@gmail.com",
    "department":"1",
    "phone_number": "9803456123",
    "date_of_birth":"1994-01-16",
    "joined_date":"2019-05-03"  
}
```
### Note:   
* "1" in department is the department id
### response  
``` json  
{
    "status": true,
    "payload": {
        "full_name": "Jane Doe",
        "phone_number": "9803456123",
        "email": "janedoe@gmail.com",
        "department": "Administration",
        "leave_issuer": "Rohin Awale",
        "image": "http://localhost:8000/static/lms_user/images/photograph.png",
        "sick_leaves": 7,
        "annual_leaves": 12,
        "compensation_leaves": 0,
        "date_of_birth": "1994-01-16",
        "joined_date": "2019-05-03",
        "id": 4
    }
}
```