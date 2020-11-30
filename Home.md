Schemy is a extremely simple, lightweight yet full featured schema validation library.
## Install
Install using npm: `npm install --save schemy`.

## Usage
```javascript
// First require Schemy
const Schemy = require('schemy');

// Then, create the schema 
const example = new Schemy({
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
#### Validate
- [Sync](https://github.com/aeberdinelli/schemy/wiki/Synchronous-validation)
- [Async](https://github.com/aeberdinelli/schemy/wiki/Async-validation#async-validation)
- [Promise](https://github.com/aeberdinelli/schemy/wiki/Async-validation#promisified-version)

#### Options
- [Required](https://github.com/aeberdinelli/schemy/wiki/Required)
- [Strict](https://github.com/aeberdinelli/schemy/wiki/Strict)
- [Min](https://github.com/aeberdinelli/schemy/wiki/Min-max-validations)
- [Max](https://github.com/aeberdinelli/schemy/wiki/Min-max-validations)
- [Custom](https://github.com/aeberdinelli/schemy/wiki/Custom-validations)
#### Types
- [Date](https://github.com/aeberdinelli/schemy/wiki/Dates)
- [String](https://github.com/aeberdinelli/schemy/wiki/String)
- [Regex](https://github.com/aeberdinelli/schemy/wiki/String#regex)
- [Enum](https://github.com/aeberdinelli/schemy/wiki/String#enum)
- [Number](https://github.com/aeberdinelli/schemy/wiki/Number)
- [Array](https://github.com/aeberdinelli/schemy/wiki/Array)
- [Function](https://github.com/aeberdinelli/schemy/wiki/Function)

#### Built-in validations
- [uuid/v1](https://github.com/aeberdinelli/schemy/wiki/uuid-v1)
- [uuid/v4](https://github.com/aeberdinelli/schemy/wiki/uuid-v4)

<br><br>