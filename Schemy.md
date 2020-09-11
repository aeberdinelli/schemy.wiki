Schemy also supports child schemas. It is very simple, instead of using a native type like String or Number, just use the previously declared schema:

```javascript
const Schemy = require('schemy');

const nameSchema = new Schemy({
    firstname: {
        type: String
    },
    lastname: {
        type: String
    }
});

const personSchema = new Schemy({
    name: {
        type: nameSchema,
        required: true
    }
});

// Then validate against the parent schema
personSchema.validate(input);
```

Since version 1.5.0, now you can just define the schema within the parent object:
```javascript
const personSchema = new Schemy({
    name: {
        firstname: { type: String },
        lastname: { type: String },
        required: true
    }
});
```