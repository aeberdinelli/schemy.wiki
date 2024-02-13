> Added in **v1.5.0**

You can just define the schema within the parent object:

```javascript
const personSchema = new Schemy({
    name: {
        firstname: { type: String },
        lastname: { type: String },
        required: true
    }
});
```

> Added in **v1.5.3**

You can also take advantage of the *short* schema declaration:

```javascript
const personSchema = new Schemy({
    name: {
        firstname: String,
        lastname: String
    }
};
```

**Note:** Keep in mind that using the short format, the property will **be required by default**.