# Simple Objects
* Immutable.
* Not live.
* Built-in immutable python classes.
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
* The term "server" can change in the future depending on how we want to logically organize the objects.
