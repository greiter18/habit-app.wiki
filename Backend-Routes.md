### Backend Routes
HTML
* `GET` / StaticPagesController#root
* API Endpoints
### users
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out


### habits

* `GET /api/habits` - returns all habits (filtered by data/params)
* `GET /api/habits/:id` - returns a specific habit
* `POST /api/habits` - creates a habit
* `PATCH /api/habits/:id` - update/ edit a habit
* `DELETE /api/habits/:id` - remove a habit