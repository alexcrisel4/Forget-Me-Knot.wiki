# Backend Routes 
## HTML 
* GET / StaticPagesController#root
 ## API Endpoints 
### Users
* POST /users - sign up
### Session 
* POST /session - log in 
* DELETE /session - log out
### Notes 
* POST /notes - Creates a new note 
* DELETE /notes/:id - Delete note 
* PATCH /notes/:id - edits a note 
* GET /notes - shows all notes for a user 
* GET /notes/:id - shows one note
### Reminders 
* POST /reminders - creates a new reminder 
* DELETE /reminders/:id - Deletes reminder 
* PATCH /reminders/:id - edits a reminder 
### Labels 
* POST /labels - creates a new label 
* DELETE /labels/:id - Deletes label 
* PATCH /labels/:id - edits a label
* GET /labels - shows all labels