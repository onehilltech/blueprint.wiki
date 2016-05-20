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
[MongoDB](https://www.mongodb.com), it uses Mongoose as the underlying 
framework to integrate with [MongoDB](https://www.mongodb.com). The 
schema definition of a Blueprint model is therefore the same as a 
Mongoose schema. You must, however, use the `Schema` class exported
from Blueprint.

```javascript
var schema = new blueprint.Schema({
  firstname: {type: String, required: true, trim: true},
  lastname: {type: String, required: true, trim: true},
});
```