users
* POST /api/users
* GET /api/users
* GET /api/users/:userId


session
* POST /api/session (login)
* DELETE /api/session (logout)

groups
* GET /api/groups (get all filtered groups)
* GET /api/groups/:id (get a single group)
* POST /api/groups (create group)
* PATCH /api/groups (update group)
* DELETE /api/groups/:id (delete group)

memberships
* POST /api/memberships (add user to group)
* DELETE /api/memberships/:id (remove user from group)

events 
* GET /api/events (get all filtered events)
* GET /api/events/:id (get a single event)
* POST /api/events (create event)
* PATCH /api/events (update event)
* DELETE /api/events/:id (delete event)

rsvps
* POST /api/rsvps (add user to event)
* DELETE /api/rsvps/:id (removes user from event)
