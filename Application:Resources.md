
## Resource Controllers

Resource controllers are a specialized implementation of a controller that 
are expected to implement the following methods:

| HTTP Method | Description              | Controller Method |
|-------------|--------------------------|-------------------|
| POST        | Create a resource        | create            |
| GET         | Get a single resource    | get               |
| GET         | Query a set of resources | getAll            |
| PUT         | Update a resource        | update            |
| DELETE      | Delete a resource        | delete            |
