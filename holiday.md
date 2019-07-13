## for all user
### get list of holidays endpoint: /v1/api/holidays
* method : GET
* content : None
## for admin
### add new holiday/s endpoint: /v1/api/holidays/create
* method : POST
* content in form-data:
  * title
  * from_date
  * to_date
  * description
  * image