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
### update holiday endpoint: /v1/api/holidays/update/<int:id>
* method : POST
* content : _same as the add new holiday/s endpoint content_ 
### delete holiday endpoint: /v1/api/holidays/delete/<int:id>
* method : GET
* content : None