All schemas in Schemy are **strict by default**. <br>

That means, any property not defined within the schema will end in a validation error.<br>
However, you can bypass this, letting you validate only a few properties but making the schema flexible, so any property not defined in the schema will be allowed.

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

## Keep in mind
If you are using async validation to get the body automatically after validating, this will not include the unknown properties by default. You need to change this by passing `true` in the `includeAll` parameter:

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

const result = await Schemy.validate({ 
    data: 'something', 
    things: [] 
}, Example, true /* this is the includeAll param */);
```

**Tip**: Visit the `getBody` method [documentation ↗](https://github.com/aeberdinelli/schemy/wiki/getBody(includeAll-=-false)) for more info