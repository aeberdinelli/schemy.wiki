> Added in v3.3.1


```js
const schema = new Schemy({
    name: {
        type: String,
        required: true,
        message: 'Please tell me your name.'
    }
});

schema.validate({});
schema.getValidationErrors(); // => ['Please tell me your name']
```