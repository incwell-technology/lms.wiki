| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/leaves-request | allows admin/HOD to view their respective leave requests  | Only admin/HOD |

A call to this API Method will display list of leave request of respective HOD
```json
{
    "status": true,
    "data": [
        {
            "id": 13,
            "full_name": "Jane Doe",
            "department": "Administration",
            "from_date": "2019-07-16",
            "to_date": "2019-07-20",
            "total_days": 5,
            "leave_type": "Annual Leave",
            "leave_reason": "Due to some family problem",
            "half_day": false,
            "notification": true
        },
        {
            "id": 12,
            "full_name": "John Wick",
            "department": "Administration",
            "from_date": "2019-07-18",
            "to_date": "2019-07-18",
            "total_days": 1,
            "leave_type": "Annual Leave",
            "leave_reason": "Due to some reasons",
            "half_day": false,
            "notification": true
        }
    ]
}
```
| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/leaves-request/`<int:id>` | allows admin/HOD to approve/reject specific leave requests  | Only admin/HOD |

### Note:
* id here is the id that is return as response in `/v1/api/leaves-request`
### body(application/json)
```json
{
	"leave_response": "1"
}
```
### Note:
* "1" for approval
* "2" for rejection
### response 
```json
{
    "status": true,
    "message": "Approval Success"
}
```
