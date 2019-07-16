| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/leaves/create | allows users to apply for leave  | All Authorized Users |
### body(apllication/json)
``` json
{
    "type": "Annual Leave",
    "from_date": "2019-07-18",
    "to_date": "2019-07-18",
    "half_day": false,
    "leave_reason": "Due to some reasons"
}
```
### response
```json
{
    "status": true,
    "payload": {
        "user": 1,
        "type": 1,
        "from_date": "2019-07-18",
        "to_date": "2019-07-18",
        "reason": "Due to some reasons",
        "half_day": false
    }
}
```
### Note:
* leave_issuer get push notification of leave request if fcm_token is given while logging in