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
### [Get] - /subtopic/{id}
Returns subtopic by id.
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
### [Get] - /topic
Returns all topics.
### [Get] - /topic/{id}
Returns topic by id.
### [Post] - /topic/{id}
Creates a new topic.
### [Delete] - /topic/{id}
Deletes a topic by its corresponding id.

## Entity Relationship Diagram
![CurriculumERD](https://docs.google.com/drawings/d/e/2PACX-1vRsQAaMd56B-EgiI8JiWaMX3koRxpP21p6SaTZJmuzxAhptIMPDBHjseSvQNaWezsMX0ktbX-8IsOqa/pub?w=960&h=720)