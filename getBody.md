Returns the data provided in the last `.validate()` call. <br />
You can pass true as the `includeAll` parameter which is `false` by default to include also the extra properties of the validated object if your schema was not strict.

```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    title: {
        type: String,
        required: true
    },
    strict: false
});

// This will validate true because we set strict as false in our schema
schema.validate({
    title: 'getBody',
    params: ['includeAll']
});

schema.getBody(); // => { title: 'getBody' }
schema.getBody(true); // => { title: 'getBody', params: ['includeAll'] }
```