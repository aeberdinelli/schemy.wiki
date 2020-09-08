Returns an array with all the validation errors produced on the last validation made from a Schemy instance. <br />
It requires that you call the `.validate()` method first.

```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    title: {
        type: String,
        required: true
    }
});

schema.validate({});
schema.getValidationErrors(); // => [ 'Missing required property title' ]
```