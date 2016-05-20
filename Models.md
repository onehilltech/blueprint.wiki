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
// app/model/Person.js
var blueprint = require ('@onehilltech/blueprint');
```

Next, define the model's schema. Since Blueprint is designed to use 
[MongoDB](https://www.mongodb.com), it uses [Mongoose](http://mongoosejs.com) 
as the underlying framework to integrate with [MongoDB](https://www.mongodb.com). 
The schema definition of a Blueprint model is therefore the same as a 
[Mongoose schema](http://mongoosejs.com/docs/guide.html). You must, however, 
use the `Schema` class exported from Blueprint.

```javascript
var schema = new blueprint.Schema({
  // First name of the person.
  first_name: {type: String, required: true, trim: true},

  // Last name of the person.
  last_name: {type: String, required: true, trim: true},
});
```

After defining the schema for a model, we must inform Blueprint to define
the model. The define model must then be exported from the module to ensure
it can be accessed by other modules.

```javascript```
const COLLECTION_NAME = 'person';
module.exports = exports = blueprint.model (COLLECTION_NAME, schema);
```

### Access the Model Definition
