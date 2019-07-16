| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/compensation/create | allows users apply for leave | All Authorized Users |
### body(application/json)
```json
{
	"days":2,
	"leave_reason":"Worked on saturday and sunday during holidays"
}
```
### response
```json
{
    "status": true,
    "payload": {
        "user": 4,
        "reason": "Worked on saturday and sunday during holidays",
        "days": 2
    }
}
```
### Note
* user in response refers to the user id
