Frontend Routes
---

Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar`
    - (main component goes here)
    - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
- `/` - home page, accessible even if `!logged_in`
  - `EventIndex`
- `/signin` - Eventbrite combines Sign up or log in
  - `SessionForm`
- `/siginin/login` - cont'd? where we enter pw
  - `SessionForm`
- `/users/:userId`
  - `ProfileComponent` - user's profile
  - `TicketIndex` - (or Events?) should show all tickets/events a user is signed up to attend
    - `TicketIndexItem`
  - `BookmarkIndex` - shows all bookmarks that a user has 'liked/bookmarked'
    - `BookmarkIndexItem`
- `/events/create` - form to create new event (on Eventbrite the path is just /create)
  - `EventForm`
- `/events/:eventId`
  - `EventShow`
- `/events/:eventId/event`
  - `EventForm`