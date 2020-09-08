Schemy is a extremely simple, lightweight schema validation library.
## Install
Install using npm: `npm install --save schemy`.

## Usage
```javascript
// First require Schemy
const Schema = require('schemy');

// Then, create the schema 
const example = new Schema({
    title: {
        type: String,
        required: true
    }
});

// And finally, you can use the schema to validate some data
const data = { title: 12 };

example.validate(data); // false
example.getValidationErrors(); // [ "Property title is a number, expected string" ]

// If you are within an async function, you can await the validation
// Keep in mind this will THROW on validation failure
await Schemy.validate(data, example);

// Or if you prefer, you can use promises
Schemy
    .validate(data, example)
    .then(...)
    .catch(...);
```

## More documentation
#### Options
- [Required](https://github.com/aeberdinelli/schemy/wiki/Required)
- [Strict](https://github.com/aeberdinelli/schemy/wiki/Strict)

#### Types
- [String](https://github.com/aeberdinelli/schemy/wiki/String)
- [Number](https://github.com/aeberdinelli/schemy/wiki/Number)
- [Array](https://github.com/aeberdinelli/schemy/wiki/Array)

#### Built-in validations
- [uuid/v1](https://github.com/aeberdinelli/schemy/wiki/uuid-v1)
- [uuid/v4](https://github.com/aeberdinelli/schemy/wiki/uuid-v4)

<br><br>