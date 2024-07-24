# Tasks

## 1. Viewing All Tasks

**Title:** View All Tasks

**As a** user,  
**I want to** view a list of all my tasks,  
**so that** I can see what needs to be done.

**Acceptance Criteria:**
- Given I am logged in, when I navigate to the "Tasks" section, I should see a list of all tasks I have created.
- The list should display the task title, status, and due date for each task.
- Tasks should be sorted by due date, with the closest due dates appearing first.


## 2. Creating a New Task

**Title:** Create New Task

**As a** user,  
**I want to** create a new task,  
**so that** I can keep track of my to-dos.

**Acceptance Criteria:**
- Given I am logged in, when I click on the "New Task" button, I should be taken to a form to create a new task.
- The form should have fields for the task title, description, status (default to pending), and due date.
- When I submit the form, the new task should be saved and I should be redirected to the list of all tasks.
- The new task should appear in the list with the correct details.

## 3. Updating an Existing Task

**Title:** Update Task

**As a** user,  
**I want to** update an existing task,  
**so that** I can modify the task details or mark it as completed.

**Acceptance Criteria:**
- Given I am logged in, when I click on a task in the list, I should be taken to a form to edit the task.
- The form should be pre-populated with the task's current details.
- I should be able to update the task title, description, status, and due date.
- When I submit the form, the changes should be saved and I should be redirected to the list of all tasks.
- The updated task should appear in the list with the modified details.

## 4. Deleting a Task

**Title:** Delete Task

**As a** user,  
**I want to** delete a task,  
**so that** I can remove tasks that are no longer needed.

**Acceptance Criteria:**
- Given I am logged in, when I click on a delete icon/button next to a task in the list, I should be asked to confirm the deletion.
- If I confirm, the task should be removed from the list and the database.
- If I cancel, the task should remain unchanged.

## 5. Viewing Task Details

**Title:** View Task Details

**As a** user,  
**I want to** view the details of a task,  
**so that** I can see more information about the task.

**Acceptance Criteria:**
- Given I am logged in, when I click on a task in the list, I should be taken to a page displaying the task's details.
- The details page should display the task title, description, status, and due date.
- There should be options to edit or delete the task from this page.

## 6. Filtering Tasks by Status

**Title:** Filter Tasks by Status

**As a** user,  
**I want to** filter my tasks by status (e.g., pending, completed),  
**so that** I can easily see which tasks are pending or completed.

**Acceptance Criteria:**
- Given I am logged in, when I navigate to the "Tasks" section, I should see filter options for task status.
- I should be able to select a status (e.g., pending, completed) and see only tasks with that status in the list.
- The filter should be applied immediately, and I should be able to clear the filter to see all tasks again.

# Notebooks

## Creating a Notebook
  - As a signed-in user, I want to be able to create a new notebook
    - When I click on the notebooks link in the dashboard nav, a create notebook modal should pop-up.
      - I should be able to input a valid name and create a new notebook

## Viewing my Notebooks
  - As a signed-in user and the owner of the notebooks, I want to be able to view a list of my notebooks
    - When I am on the ‘/notebooks’ page:
      - I can read and access all of my notebooks
    - When I am on the ‘/notebooks/:id’
      - I can see all of my notes in the selected notebook

## Update a Notebook
  - As a signed-in user and the owner of the notebook, I want to be able to update my notebook
    - When I am on the ‘/notebooks’ page:
      - I can click an edit button that is visible on hover
        - This should bring me to the ‘/notebooks/:id/edit’ page
          - So I can edit the notebook

## Deleting a Notebook
  - As a signed-in user and the owner of the notebook, I want to be able to delete my notebook
    - When I am on the ‘/notebooks’ page:
      - I can click a delete button that is visible on hover
      - A confirmation modal pops up to confirm the delete

# Notes

## Create
**Title**: Create a Note

As a user…
I want to: be able to create a new note
So that I: can keep organized

**Acceptance Criteria**:
* When I am logged in, I should be able to always create a new note from the navigation menu
* When I click on the button to create a new note, I should be navigated to the notes section
* Notes should be ordered by date (descending)

## Read
**Title**: View a note

As a user…
I want to: be able to view all of my notes in one place
So that I: can visualize all of my most recent notes

**Acceptance Criteria**:
* When I am logged in and click on the ‘Notes’ button I should be able to view my notes in descending order
* When I am logged in and on the Home page, I want to see the top 3 most recent notes and be able to interact with them

## Update
**Title**: Update a note

As a user…
I want to: be able to edit any of the notes I created
So that I: can change and update any necessary information

**Acceptance Criteria**:
* When I am logged in and click on the ‘Notes’ button my most recent note should be pulled up and ready to be edited
* When I click on any of my notes, it should fill the doc screen with its contents ready to be edited
* When editing I want to be able to edit the font, page layout, etc.
* Edits should remain upon refresh and navigation from and to the edited note

## Delete
**Title**: Delete a note

As a user…
I want to: be able to delete any of my notes
So that I: can keep up with best practices for organization

**Acceptance Criteria**:
* When I click on a note, I want the option to delete to be in a dropdown with no confirmation
* Note should be deleted without refresh

# Tags

## Creating a tag
- As a signed-in user I want to be able to create a new tag
- When I am on the tags page:
- I can click a create tab button
- A modal appears to name and confirm the tag
- I can assign notes to the newly created tag
- When I am on a note:
- There is a section for displaying tags where I can also create a new tag

## Deleting a tag
- As a signed-in user and owner of a note I want to be able to delete or edit tags
- When I am on the tags page:
- There is a hover over option to delete or edit a tag
- Clicking the delete option will open a modal to confirm

## See All Tagged Notes
- As a signed-in user I want to be able to click on a tag and see all notes which share that tag
- When I am on a note with tags:
- I can click a specific tag which takes me to a page which contains all notes which share that tag

## Search For Tags
- As a signed-in user I want to be able to use a search function to enter the name of a tag and have the search results return all notes with that tag
- When I am on my home page or the tags page:
- There is a search bar to enter the tag name

