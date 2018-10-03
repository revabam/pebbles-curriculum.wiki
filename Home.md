# Welcome to the pebbles-curriculum wiki!
The Curriculum Service application for the Pebbles Microservice Ecosystem.  Provides an API for creating, viewing and editing the curriculums that are utilized by the BAM client.

## ## End Points
## ~Http method

### ##/curriculums
### ~Get
Returns all curriculums currently in the database.

### ~Post
Saves a new curriculum to the database and returns the saved curriculum.

### ~Put
Updates a curriculum that is already saved to the database, then returns the updated curriculum.

## ###/curriculums/{id}
### ~Get
Returns a curriculum in the database with by its id. 

## /curriculum/days
### ~Get
Returns all days within the database.

### ~Post
Saves a new day within the database, then returns the saved day.

### ~Put
Updates a day that is in the database, then returns the updated day.

## ###/curriculums/days/{curriculumWeekId}/{dayNum}
### ~Get
Returns a day based off of its weekId and dayNum.

## ###/curriculums/days/{id}
### ~Delete 
Deletes an curriculum from the database with the id passed in.
### ~Get
Returns the curriculum with the given id.

## /curriculum/weeks
### ~Get
Returns all weeks within the database.

### ~Post
Saves a new week within the database, then returns the saved week.

### ~Put
Updates a week that is in the database then returns the updated week.

## ##/curriculum/weeks/{id}
## ~Delete
Deletes a week from the database with the given id.

## ~Get
Returns the week from the database with the given id.

## ##/curriculum/weeks/{id}/{week}
### ~Get
Returns the week from the database with the given week number and id.

## ##/subtopic
### ~Get
Retrieves all subtopics from the database.
### ~Post
Saves a new subtopic to the database.
**

## Entity Relationship Diagram
![CurriculumERD](https://docs.google.com/drawings/d/e/2PACX-1vQad1PK7L0VPw9taDULe6BmjDK6NTrR2ioi6BIwh-C-wx0DL5Dtl8mpTfO1jZ4uC78Bojyv-Xj2IRrk/pub?w=960&h=720)