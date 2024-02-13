<small><i>- Added in v3.3.1</i></small>

You can add a custom message when the validation fails without the need for a custom validator function.

Example:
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