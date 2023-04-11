store = {
    session:{
      user:{id:xxx, email:xxx, username:xxx}
    }
    lists:{
      allLists:{
        /*normalized data with id as key*/
        listIdKey: {id:xxx, name:xxx, user_id:xxx}
      }
      singleList:{
        id:xxx, name:xxx, user_id:xxx, tasks:[]
      }
    }
    tasks:{
      allTasks:{
        /*normalized data with id as key*/
        taskIdKey: {id:xxx, name:xxx, list_id:xxx, user_id:xxx, due_date:xxx,  completed:xxx, created_at:xxx}
        numCompleted: xxx
        numIncompleted: xxx
      }
      singleTask:{
        id:xxx, name:xxx, list_id:xxx, user_id:xxx, due_date:xxx,  completed:xxx, created_at:xxx
      }
    }
    search:{
      searchResults:{
        /*normalized data with id as key*/
        taskIdKey: {id:xxx, name:xxx, list_id:xxx, user_id:xxx, due_date:xxx,  completed:xxx, created_at:xxx}
      }
    }

}