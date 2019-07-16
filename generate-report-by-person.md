| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/generate-report-by-person/`<int:id>` | allows admin/HOD to generate leave report of users of their department | All Authorized Users |
### Note:
* id here is the user id
### response
```json
{
    "status": true,
    "payload": {
        "leave_of_lmsUser": [
            {
                "from": "2019-07-18",
                "to": "2019-07-18",
                "half_day": false,
                "total_days": 1
            }
        ],
        "lms_user": "John Wick"
    }
}
```