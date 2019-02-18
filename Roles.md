# Editor

- Can create Activities in Volume.
- Can create new Activity Versions by updating existing Activities.
- Sets all defaults, including scheduled notifications.

# Manager

- Adds and deletes Editor, User, and Viewer roles to/from Volumes.
- Cannot modify notification schedules or edit Activities (unless has permission through another role).

# Owner

- Role assigned to Volume creator when a new Volume is created.
- Adds and deletes Managers and Owners to/from Volume.
- Each Volume must have at least one Owner. No minimum numbers are required for any other roles.

# User

- Can use app, perform Activities in Volume.

# Viewer

- Can view user responses, scores for assigned Users.

---

# v0.2

[[[images/User-access-control-diagram-2.png|Mongo components: Users, Collections, and Groups]]](images/User-access-control-diagram-2.dia)
Black crow's feet indicate legal numbers of such pairwise entity relationships ({0, 1, 0 or 1, 0 or many, 1 or many}). Blue unfilled arrows indicate editorial privileges. Red double arrows indicate cascading permissions and licenses.

## Group-level roles

### Editor

- Can create Activities in Volume.
- Can create new Activity Versions by updating existing Activities.
- Sets all defaults, including scheduled notifications.

### Manager

- Adds and deletes Editor, User, and Viewer roles to/from Volumes.
- Cannot modify notification schedules or edit Activities (unless has permission through another role).

## User-level roles

### User

- Can use app, perform Activities in Volume.

### Viewer

- Can view user responses, scores for assigned Users.
