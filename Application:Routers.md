### Overview

Routers define the paths accessible to a client, and direct client requests to
methods on a [[controller|Application:Controllers]]. 

### Location

All routers are located in `app/routers` directory. Router files must have the 
suffix `Router.js`. Routers can be located in subdirectories, which becomes the
base path for routes defined in the router. For example, a router located in 
`app/routers/v1/CommentsRouter.js` will have a base path of `/v1`.

### Defining a router



Happy Coding!