All schemas in Schemy are **strict by default**. <br>
That means, any property not defined within the schema will end in a validation error.<br>
However, you can bypass this, allowing to validate only a few properties but making the schema flex, so any property not defined in the schema will be allowed.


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