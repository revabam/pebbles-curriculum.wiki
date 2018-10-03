# Welcome to the pebbles-curriculum wiki!
The Curriculum Service application for the Pebbles Microservice Ecosystem.  Provides an API for creating, viewing and editing the curriculums that are utilized by the BAM client.

# **## End Points**
# **~Http method**

## ###/curriculums
### ~Get
Returns all curriculums currently in the database.

### ~Post
Saves a new curriculum to the database and returns the saved curriculum.

### ~Put
Updates a curriculum that is already saved to the database, then returns the updated curriculum.

###/curriculums/{id}
### ~Get
Returns a curriculum in the database with by its id. 
**

## Entity Relationship Diagram
![CurriculumERD](https://docs.google.com/drawings/d/e/2PACX-1vQad1PK7L0VPw9taDULe6BmjDK6NTrR2ioi6BIwh-C-wx0DL5Dtl8mpTfO1jZ4uC78Bojyv-Xj2IRrk/pub?w=960&h=720)