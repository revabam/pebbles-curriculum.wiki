# Curriculum Controller
### [Get] - /curriculums
Returns all available curriculums
### [Get] - /curriculums/{id}
Returns curriculum by its id.
### [Post] - /curriculums
Saves a new curriculum to the database and returns the saved curriculum.
### [Put] - /curriculums
Updates a curriculum that is already saved to the database, then returns the updated curriculum.

# Curriculum Day Controller
### [Get] -/curriculums/days
Returns all curriculum days.
### [Get] -/curriculums/days{curriculumWeekId}/{dayNum}
Returns a curriculum with id and day number.
### [Get] -/curriculums/days{id}
Returns a curriculum with id.
### [Post] -/curriculums/days
Creates a curriculum for a day.
### [Put] -/curriculums/days
Updates a curriculum for a day.
### [Delete] -/curriculums/days{id}
Deletes a curriculum day with id.

# Curriculum Week Controller
### [Get] - /curriculums/weeks
Returns all available curriculums by week.
### [Get] - /curriculums/weeks/{id}
Returns curriculum by its corresponding id.
### [Get] - /curriculums/weeks/{id}/{week}
Returns curriculum by its id and week id.
### [Post] - /curriculums/weeks
Saves a new curriculum week to the database.
### [Put] - /curriculums/weeks
Updates a curriculum week that is already saved to the database.
### [Delete] - /curriculums/weeks/{id}
Deletes a curriculum week by its corresponding week id.

# Subtopic Controller
### [Get] - /subtopic 
Returns all subtopics.
### [Get] - /subtopic/day
Returns all subtopics for a day.
### [Post] - /subtopic 
Creates a subtopic.
### [Post] - /subtopic/day
Creates a subtopic for a day.

### [Put] - /subtopic/day
Updates a subtopic by the corresponding day id.
### [Delete] - /subtopic/day/{id}
Deletes a subtopic by its corresponding day's id.
### [Delete] - /subtopic/{id}
Deletes a subtopic by its corresponding subtopic id.

# Topic Controller Controller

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