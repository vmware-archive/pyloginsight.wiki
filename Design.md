The classes declared in the pyloginsight does not directly map to the Log Insight API, but strives to be a pythonic represenation of the objects on the Log Insight server.  The library tries to align with users intents.  The terminology from product documentation and user interface is preferred over the terminology used by the API documentation.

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
* The thing that you send to the server is the same class as the thing that you get from the server.
* Responsible for serialization of things sent to and returned from the server.
* Examples: Roles, Users, and Datasets.

# Server Object
* Immutable.
* Live.
* Only immutable object type that has attributes that are mutable (Collections).
* The term "server" can change in the future depending on how we want to logically organize the objects.

# Next Steps
1. Implement a namedtuple function where defaults can be specified.
2. Correct the API documentation for `roles` resource.
3. Declare a `Role` class using the function from step 2.
4. Implement a `Roles` class using `ServiceDictMixin`, `AppendableServerDictMixin`, and `ServerAddressableObject` and implement `append`, `__getitem__`, and `__setitem__` methods that accept or return `Role` (from step 3) objects.
5. Repeat steps 2-3 for any API resources that we want to represent in pyloginsight. 
