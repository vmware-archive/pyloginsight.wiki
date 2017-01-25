# Simple Objects
* Immutable.
* Not live.
* Mostly not explicitly defined.
* Mostly built-in immutable python classes.
* Examples: String, Integer, and IP Address.

# Complex Objects
* Immutable
* Not live.
* Explicitly defined.
* A named tuple of simple objects.
* Examples: Role, User, and Dataset.

# Collection Objects
* Mutable.
* Live.
* No caching.
* Modifications and retrieval results in server communication.
* Examples: Roles, Users, and Datasets.

# Server Object
* Immutable.
* Live.
* Only immutable object type that has attributes that are mutable (Collections).
