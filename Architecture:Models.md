### Overview

Models are data objects serialized/deserialized to/from the database.

### Location

All models are located in `app/models` directory. Models can also be
placed in subdirectories in `app/models` to improve organization.

### Defining a model

Models are defined by their schema. The model's schema defines the different
fields of the model. Each field can attributes that defines its semantics.

To define a model, first include `blueprint` in your model file:

```javascript
// app/models/Person.js
var blueprint = require ('@onehilltech/blueprint');
```

Next, define the model's schema. Since uses [Mongoose](http://mongoosejs.com) 
as the underlying framework to integrate with [MongoDB](https://www.mongodb.com). 
The schema definition of a Blueprint model is therefore the same as a 
[Mongoose schema](http://mongoosejs.com/docs/guide.html). You must, 
however, use the `blueprint.Schema` class exported from Blueprint.

```javascript
var schema = new blueprint.Schema({
  // First name of the person.
  first_name: {type: String, required: true, trim: true},

  // Last name of the person.
  last_name: {type: String, required: true, trim: true},
});
```

After defining the model's schema, we must inform Blueprint to define
the model. The defined model must then be exported from the module to 
ensure it can be accessed by other modules.

```javascript
const COLLECTION_NAME = 'person';
module.exports = exports = blueprint.model (COLLECTION_NAME, schema);
```

The final file should look as follows:

```javascript
// app/models/Person.js
var blueprint = require ('@onehilltech/blueprint');

var schema = new blueprint.Schema({
  // First name of the person.
  first_name: {type: String, required: true, trim: true},

  // Last name of the person.
  last_name: {type: String, required: true, trim: true},
});

const COLLECTION_NAME = 'person';
module.exports = exports = blueprint.model (COLLECTION_NAME, schema);
```

### Access the Model Definition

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