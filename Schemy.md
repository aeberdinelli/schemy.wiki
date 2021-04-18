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

And since version 1.5.3, you can take advantage of the *short* schema declaration:

```javascript
const personSchema = new Schemy({
    name: {
        firstname: String,
        lastname: String
    }
};
```

**Note:** Keep in mind that using the short format, the property will **be required by default**.

***

If using an older version, just use a previously declared schema as the type:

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