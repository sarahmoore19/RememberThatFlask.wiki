## Tasks 'api/tasks'
### get
* all tasks for current user (get '/all') pass in user id
> list of dictionaries(instances.to_dict)
(filter by completed and uncompleted on the frontend)

* get single task by id (get '/<int:id>')

* query for tasks (completed and incomplete)

### create
* create task (post '/') pass in user id, optionally pass in list id

### update
* mark completed by id (put '/:task_id') 

### delete
delete task by id (delete '/:task_id') 
***

## Lists 'api/lists'

### get
* all lists for current user (get '/all') pass in user id 
return a list(array) of all List instance objects for a user

* get single list by id (get '/<int:id>')
> in component we need to filter through this list's tasks to get completed and incompleted
> include number of tasks that are completed and number of tasks that are not completed 
returns a single List instance object

### create
* create list (post '/') pass in user id

### update
* add task to list by list/task id (put '/<int:list_id>/tasks/<int:task_id>')

### delete
* delete list by list id (delete '/<int:id>')