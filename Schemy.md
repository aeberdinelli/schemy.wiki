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