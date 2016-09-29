## Overview

Models are data objects serialized/deserialized to/from a data store, such 
as a database.

## Location

All models are located in `app/models` directory. Models can also be
placed in subdirectories in `app/models` to improve organization.

## Defining a model

See the most appropriate Blueprint.js module to define a model for your
target data store:

* [blueprint-mongodb](https://github.com/onehilltech/blueprint-mongodb)

## Accessing the model definition

The model definition can be accessed two ways. The first method is to
import the model into the target module:

```javascript
var Person = require ('../models/Person');
```

The second method is accessing the model via the Blueprint application:

```javascript
var blueprint = require ('@onehilltech/blueprint');
var Person = blueprint.app.models.Person;
```

In the latter approach, the `models` object has the same nesting
structure as the `app/models` directory. 

Happy Coding!