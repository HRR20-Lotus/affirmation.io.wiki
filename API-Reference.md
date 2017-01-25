```

/allposts
* GET - gets every affirmation

/posts/:phase
* GET - gets every affirmation for a specific phase
* POST - adds an affirmation to a specific phase

/posts/:phase/:id/:email
* GET - gets a specific affirmation from a user
* PUT - updates a specific affirmation from a user
* DELETE - deletes a specific affirmation from a user

/posts/:phase/:id/vote/:vote
* POST - adds sentiment count to a specific affirmation
* PUT - updates a sentiment count to a specfic affirmation

/posts/:phase/:id/favorite/:favorite
* GET - get all affirmations that a user favorited
* POST - add a favorite to a specific affirmation
* PUT - remove a favorite from a specific affirmation

/posts/:phase/:id/flag/:flag
* POST - add a flag to a specific affirmation
* PUT - remove a flag from a specific affirmation

/users
* GET - get all users
* POST - add a user

/users/:email
* GET - get a specific user
* PUT - update a specific user
* DELETE - delete a specific user

```