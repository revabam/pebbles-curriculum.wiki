# Welcome to the pebbles-curriculum wiki!
The Curriculum Service application for the Pebbles Microservice Ecosystem.  Provides an API for creating, viewing and editing the curriculums that are utilized by the BAM client.

## End Points

### GET /
Gets all of the curriculum objects in the database.

### GET /{id}
Gets a single curriculum object with the specified ID.

### GET /topics/{id}
Gets all of the topic objects associated with the curriculum of the given ID.

### GET /subtopics/{id}
Gets all of the subtopic objects associated with the curriculum of the given ID.

### POST /
Adds the curriculum object in the request body to the database.

### POST /topics/{id}/{week}
Adds the topic object in the request body to the database and associates it with a given week of a given curriculum.

### POST /subtopics
Adds the subtopic object in the request body to the database.

### PUT /
Checks if the curriculum object in the request body relates to a curriculum object in the database, and if it does it uses the updates the database object with the fields from the request body object.  Else it returns an HTTP status code of 404.

### PUT /topics
Checks if the topic object in the request body relates to a topic object in the database, and if it does it uses the updates the database object with the fields from the request body object.  Else it returns an HTTP status code of 404.

### PUT /subtopics
Checks if the subtopic object in the request body relates to a subtopic object in the database, and if it does it uses the updates the database object with the fields from the request body object.  Else it returns an HTTP status code of 404.

### PUT /topics
Checks if the topic object in the request body relates to a topic object in the database, and if it does it attaches it to the given curriculum on the given week.  Else it returns an HTTP status code of 404.

***

## Entity Relationship Diagram
![CurriculumERD](https://docs.google.com/drawings/d/e/2PACX-1vQad1PK7L0VPw9taDULe6BmjDK6NTrR2ioi6BIwh-C-wx0DL5Dtl8mpTfO1jZ4uC78Bojyv-Xj2IRrk/pub?w=960&h=720)