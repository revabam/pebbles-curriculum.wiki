# Welcome to the pebbles-curriculum wiki!
The Curriculum Service application for the Pebbles Microservice Ecosystem.  Provides an API for creating, viewing and editing the curriculums that are utilized by the BAM client.

<h1> Http Endpoints </h1>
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
Saves a new subtopic to the database, then returns it.

## ##/subtopic/day
### ~Get
Retrieves all day subtopics from the database.
### ~Post
Saves a new day subtopic in the database, then returns it. 
### ~Put
Updates a day subtopic in the database, then returns the updated database.

## ##/subtopic/day/{id}
### ~Delete
Deletes a day subtopic from the database with the id submitted.

## ##/subtopic/{id}
### ~Delete
Deletes a subtopic from the database with the id submitted.
### ~Get
Returns an subtopic from the database with the requested id.

## ##/topic
### ~Get
Returns all topics from the database.
### ~Post
Saves a new topic in the database, then returns the saved topic.

## ##/topic/{id}
### ~Delete
Deletes a topic from the database with the requested id.
### ~Get
Returns a topic from the database with the requested id.
**

## Entity Relationship Diagram
![CurriculumERD](https://docs.google.com/drawings/d/e/2PACX-1vRsQAaMd56B-EgiI8JiWaMX3koRxpP21p6SaTZJmuzxAhptIMPDBHjseSvQNaWezsMX0ktbX-8IsOqa/pub?w=960&h=720)

