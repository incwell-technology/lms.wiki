| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/leave-history | allows users to view their leave history | All Authorized Users |

### response
``` json
{
    "status": true,
    "payload": [
        {
            "date": "2019-07-16",
            "leave": {
                "full_name": "John Wick",
                "leaves": [
                    {
                        "leave_type": "Annual Leave",
                        "from_date": "2019-07-18",
                        "to_date": "2019-07-18",
                        "days": 1,
                        "id": 12,
                        "leave_pending": false,
                        "leave_approved": true
                    }
                ]
            },
            "compensation_leave": {
                "full_name": "John Wick",
                "leaves": [
                    {
                        "days": 1,
                        "id": 3,
                        "leave_pending": false,
                        "leave_approved": false
                    }
                ]
            }
        }
    ]
}
```