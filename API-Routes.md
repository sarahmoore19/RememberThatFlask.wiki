## Tasks 'api/tasks'
### get
* all tasks by user id (get'/<int:user_id>')
> list of dictionaries(instances.to_dict)
(filter by completed and uncompleted on the frontend)

* all tasks by list id (get'/<int:list_id>')
> list of dictionaries(instances.to_dict)
(filter by completed and uncompleted on the frontend)

* query for tasks (completed and incomplete)

### create
create task by user id (post '/<int:user_id>')
create task by list id (post '/<int:list_id>')

### update
* mark completed by id (put '/<int:id>')
* add task to list by list/task id (get'/<int:user_id>/<int:list_id>') (also on update task)

### delete
delete task by id (delete '/<int:id>')
***

## Lists 'api/lists'

### get
* all lists by user id (get'/<int:user_id>') 
> include number of tasks that are completed and number of tasks that are not completed 

### create
* create list by user id (get'/<int:user_id>')

### update
* add task to list by list/task id (get'/<int:user_id>/<int:list_id>') (also on update task)

### delete
* all lists by user id (get'/<int:user_id>')