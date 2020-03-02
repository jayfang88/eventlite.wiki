Backend Routes
===

## HTML
- `GET /StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:id` - returns the user's information
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `events`
- `GET /api/events` - returns relevant events (filtered by `data/params`)
- `GET /api/events/:id` - returns event
- `POST /api/events` - creates new event
- `PATCH /api/events/:id` - edits event
- `DELETE /api/events/:id` - deletes event

### `tickets`
- `POST /api/events/:event_id/tickets` - creates ticket for event, links to user
- `DELETE /api/events/:event_id/tickets` - deletes ticket/cancels order

### `bookmarks`
- `POST /api/events/:event_id/bookmarks` - bookmarks an event
- `DELETE /api/events/:event_id/bookmarks` - removes bookmark for event