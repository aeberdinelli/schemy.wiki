All schemas in Schemy are **strict by default**. <br>

That means, any property not defined within the schema will end in a validation error.<br>
However, you can bypass this, allowing to validate only a few properties but making the schema flex, so any property not defined in the schema will be allowed.

## Defining strict setting
```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: String,
        required: true
    }
}, {
    // This defines the schema as not strict
    strict: false
});

// Now, this will validate as correct
Example.validate({ data: 'something', things: [] });
```
## Defining strict setting within the schema
You can also include the `strict: false` setting within the schema, but this will remove the posibility of using the `strict` name for a property of your schema.

```javascript
const Example = new Schemy({
    name: String,
    strict: false
});

// This will validate as correct too
Example.validate({ name: 'Alan', middlename: 'Emanuel' });
```