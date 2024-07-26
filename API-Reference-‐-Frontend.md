# Notebooks

## All Notebooks

* URL: "/notebooks"
* Auth Required: True
* Content:
    * This will show a list of all the user's notebooks

## Selected Notebook

* URL: "/notebooks/:id"
* Auth Required: True
* Content:
    * This will show a list of all the notes inside the selected notebook

## Edit Selected Notebook

* URL: "/notebooks/:id/edit"
* Auth Required: True
* Content:
    * This will have a form to edit the notebook

## Delete Selected Notebook

* URL: "/notebooks"
* Auth Required: True
* Content:
    * This will be a modal that can be accessed on the list of notebooks and when selecting a notebook.

# Notes

## Notes of logged in user 
* Method: GET
* URL: /notes

**When viewing the notes of the current user:**
1. A note navigation bar will have all of the users notes in the default or chosen notebook (notebook name displayed up top) or with the title 'Notes' by creation date in descending order
2. Each note displays the title and date of creation or last updated (format options: MM/DD/YYYY or Month DD, ####)
3. The most recent note will be displayed in the editor


## Create a note of logged in user
* Method: POST
* URL: /notes

**When creating a note of the current user:**
1. The button to create a new note should be located in the navigation bar
2. When the 'New Note' button is clicked, the editor along with the note navigation will pop up
3. The title and first (20) characters will show followed by '...'
4. When the 'New Note' button is clicked again, the new note will have a placeholder title of 'Untitled' and appear above the older note in the note navigation

## Update a note of logged in user
* Method: PUT
* URL: /notes/:noteid
* Note: after clicking the 'New Note' button, the user should immediately be directed to the editor, specifically the title

**When updating the notes of the current user:**
1. The editor will display the title of the note at the top of the editor
2. Below the title will be the tools of the editor, including but not limited to:
* Font style
* Bold
* Italicized
* Unordered list
* Ordered list
3. Below the editor tools will be the editor text screen which will:
* allow the user to type in the designated text area and no where outside it
* have a blinking cursor to indicate where the user is typing
* be able to click or user arrow keys to navigate between characters
* be able to backspace, ??select, and copy and paste??

## Delete a note of logged in user
* Method: DELETE
* URL: /notes/:noteid

**When deleting a note of the current user:**
1. The delete button will either be an icon to the far right of the title in the editor, or accessible through a drop down menu in the same location
2. The delete button will have a pop up confirmation with two options: 'Yes, Delete' and 'No, do not Delete'

# Tasks


**GET /tasks**

-   Fetches a list of tasks for the logged-in user.
-   Displays task details such as title, description, status, due date, and priority.

**POST /tasks**

-   Creates a new task with the provided details.

Request Body:
```json
{

"title": "Task Title",

"description": "Task Description",

"status": "pending",

"due_date": "YYYY-MM-DD",

"priority": "low|medium|high"

}
```

**PUT /tasks/**

-   Updates an existing task with new details.

Request Body:
```json
{

"title": "Updated Task Title",

"description": "Updated Task Description",

"status": "pending|completed",

"due_date": "YYYY-MM-DD",

"priority": "low|medium|high"

}
```

**DELETE /tasks/**

-   Deletes the specified task.

#### Task Details Page

This page displays the details of a single task, including options to edit or delete the task.

**GET /tasks/**

-   Fetches the details of a specific task by its ID.
-   Displays task details such as title, description, status, due date, and priority.

**POST /tasks/status**

-   Updates the status of the specified task.
-   Request Body:

Request Body:
```json
{

"status": "pending|completed"

}
```

**POST /tasks/priority**

-   Updates the priority of the specified task.

Request Body:
```json
{

"priority": "low|medium|high"

}
```

#### Potential Additional Endpoints

These endpoints allow for managing task attributes such as reminders and tags.

**POST /tasks/reminder**

-   Sets a reminder for the specified task.

Request Body:
```json
{

"reminder_time": "HH:MM",

"reminder_date": "YYYY-MM-DD"

}
````

**DELETE /tasks/reminder**

-   Removes the reminder for the specified task.

**POST /tasks/tags**

-   Adds tags to the specified task.

Request Body:
```json
{

"tags": ["tag1", "tag2"]

}
```

**DELETE /tasks/tags**

-   Removes tags from the specified task.

Request Body:
```json
{

"tags": ["tag1", "tag2"]

}
```
# Tags