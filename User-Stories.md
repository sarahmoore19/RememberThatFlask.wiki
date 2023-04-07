# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Tasks

### Create Tasks

* As a logged in user, I want to be able to post new Tasks.
  * When I'm on the `/task/all` page:
    * I can write and submit a new Tasks.
      * So that I can keep track of tasks I need to do.

### Viewing Tasks

* As a logged in user, I want to be able to view all my tasks.
  * When I'm on the `/task/all` page:
    * I can view all posted tasks.
      * So that I can read and interact with my tasks.
  * When I'm on the `/search` page:
    * I can view the posted tasks with search keyword.
      * So that I can read and interact with my tasks.
 
* As a logged in user, I want to be able to view a specific task and its associated task information (due date, list).
  * When I'm on the `/task/:id` page:
    * I can view the content of the task, as well as the associated due date and list.
      * So that I can read and interact with the task

### Updating Task

* As a logged in user, I want to be able to edit my task by clicking task title.
  * When I'm on the `/task/all`, `/task/:taskId`, or `/list/:listId/:taskId` pages:
    * I can click "Edit" icon to make permanent changes to task I have posted.
      * So that I can fix any errors I make in my task.

### Deleting Task

* As a logged in user, I want to be able to delete my task by clicking a Delete button associated with the task anywhere that task appears.
  * When I'm on the `/task/all`, `/task/:taskId`, or `/list/:listId/:taskId` pages:
    * I can click "Delete" to permanently delete a task I have posted.
      * So that when I realize I don't need to keep track of the task, I can easily remove it.


## Lists

### Create Lists

* As a logged in user, I want to be able to create new list.
  * When I'm on the `/task/all` page:
    * I can click on the ADD icon to open a modal to create new list.
      * So that I can categorize tasks with list.

### Viewing Lists

* As a logged in user, I want to be able to view all my lists.
  * When I'm on the `/task/all` page:
    * I can view all lists.
      * So that I can read and interact with my lists.

* As a logged in user, I want to be able to view a specific list and its associated tasks.
  * When I'm on the `/list/:id` page:
    * I can view the content of the list, as well as the associated tasks.
      * So that I can read and interact with the tasks inside the list

### Updating List

* As a logged in user, I want to be able to edit my task by clicking task title.
  * When I'm on the `/task/all` pages:
    * I can click "Edit" icon to make permanent changes to list I have made.
      * So that I can update the name of the list.

### Deleting List

* As a logged in user, I want to be able to delete my list by clicking a Delete button associated with the list anywhere that list appears.
  * When I'm on the `/task/all` pages:
    * I can click "Delete" to permanently delete a list I have made.
      * So that when I realize I don't need list and the tasks inside, I can easily remove it.

## List summary

### Viewing List Summary

* As a logged in user, I want to be able to view summary of my lists.
  * When I'm on the `/list/:listId` page:
    * I can view the summary of the list.
      * So that I can view my list to know total number of tasks and tasks completed.

## Search

### Viewing Tasks

* As a logged in user, I want to be able to view all my tasks.
  * When I'm on the any page:
    * redirect to search page after enter the keyword.
      * So that I can read and interact with my tasks with search keyword.
  * When I'm on the `/search` page:
    * I can view the posted tasks with search keyword.
      * So that I can read and interact with my tasks with search keyword.