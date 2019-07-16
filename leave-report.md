| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| POST | /v1/api/leaves/report | allows admin/HOD to generate leave report | Admin/HOD only |
### body(application/json)
```json
{
	"from_date":"2019-07-01",
	"to_date":"2019-08-23"
}
```
### response
```json
{
    "status": true,
    "payload": {
        "reports": [
            [
                "Jane Doe",
                {
                    "id": 4,
                    "total_days": 5
                }
            ],
            [
                "John Wick",
                {
                    "id": 2,
                    "total_days": 1
                }
            ]
        ],
        "from_date": "2019-07-01",
        "to_date": "2019-08-23"
    }
}
```

| METHOD | ROUTES | DESCRIPTION | ALLOWED USERS |
| :---: | :---: | :---: | :---: |
| GET | /v1/api/leaves/report/`<int:id>` | allows admin/HOD to view leave report of specific user | Admin/HOD only |
### Note:
* id here is user id that is in the response of `/v1/api/leaves/report`
### response
```json
{
    "status": true,
    "payload": {
        "full_name": "Jane Doe",
        "leaves": [
            {
                "leave_type": "Annual Leave",
                "from_date": "2019-07-16",
                "to_date": "2019-07-20",
                "days": 5,
                "id": 13,
                "half_day": false,
                "leave_pending": false,
                "leave_approved": true
            },
            {
                "leave_type": "Annual Leave",
                "from_date": "2019-07-16",
                "to_date": "2019-07-20",
                "days": 5,
                "id": 14,
                "half_day": false,
                "leave_pending": true,
                "leave_approved": false
            }
        ],
        "image_url": "http://localhost:8000/static/lms_user/images/photograph.png",
        "deapartment": "Administration",
        "phone": "9803456123"
    }
}
```