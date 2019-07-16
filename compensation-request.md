| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/compensation-request | allows admin/HOD to view compensation requests  | Only admin/HOD |
```json
{
    "status": true,
    "data": [
        {
            "id": 2,
            "full_name": "Jane Doe",
            "department": "Administration",
            "leave_reason": "Worked on saturday and sunday during holidays",
            "days": 2,
            "notification": true
        }
    ]
}
```
| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/compensation-request/`<int:id>` | allows admin/HOD to view compensation request | Admin/HOD only |
### Note:
* id here is the id that is return as response in /v1/api/compensation-request
### body(apllication/json)
```json
{
	"leave_response": "1"
}
```
### Note:
* "1" for approval
* "2" for rejection

### response
``` json
{
    "status": true,
    "message": "Approval Success"
}
```