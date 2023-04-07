## Tasks 'api/tasks'
### get
* all tasks by user id (get '/all/<int:user_id>')
> list of dictionaries(instances.to_dict)
(filter by completed and uncompleted on the frontend)

* get single task by id (get '/<int:id>')

* query for tasks (completed and incomplete)

### create
* create task by user id (post '/<int:user_id>')

### update
* mark completed by id (put '/<int:id>')

### delete
delete task by id (delete '/<int:id>')
***

## Lists 'api/lists'

### get
* all lists by user id (get '/all/<int:user_id>') 
> include number of tasks that are completed and number of tasks that are not completed 

* all tasks by list id (get '/<int:list_id>/tasks')
> list of dictionaries(instances.to_dict)
(filter by completed and uncompleted on the frontend)

* get single list by id (get '/<int:id>')

### create
* create list by user id (post '/<int:user_id>')
* create task by list id (post 'tasks/<int:list_id>')

### update
* add task to list by list/task id (put '/<int:list_id>/tasks/<int:task_id>')

### delete
* delete list by list id (delete '/<int:id>')