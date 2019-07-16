| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/users | allows users to view users | All Authorized Users |

A call to this API Method will display list of users
### response
```json
{
    "status": true,
    "data": [
        {
            "generate_report_access": true,
            "full_name": "John Wick",
            "email": "wickboy@gmail.com",
            "phone": "",
            "department": "Administration",
            "leave_issuer": "Rohin Awale",
            "image": "http://localhost:8000/static/lms_user/images/photograph.png"
        },
        {
            "generate_report_access": true,
            "full_name": "Rohin Awale",
            "email": "rohinawale331@gmail.com",
            "phone": "",
            "department": "Administration",
            "leave_issuer": "John Wick",
            "image": "http://localhost:8000/static/lms_user/images/photograph.png"
        },
        {
            "generate_report_access": false,
            "full_name": "John Doe",
            "email": "johndoe@gmail.com",
            "phone": "98010364656",
            "department": "Administration",
            "leave_issuer": "Rohin Awale",
            "image": "http://localhost:8000/static/lms_user/images/photograph.png"
        },
        {
            "generate_report_access": false,
            "full_name": "Jane Doe",
            "email": "janedoe@gmail.com",
            "phone": "9803456123",
            "department": "Administration",
            "leave_issuer": "Rohin Awale",
            "image": "http://localhost:8000/static/lms_user/images/photograph.png"
        }
    ]
}
```