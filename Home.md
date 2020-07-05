Schemy is a extremely simple, lightweight schema validation library.

## What's wrong with the existing alternatives?
Nothing. Joi is amazing, and if you use MongoDB you can also take advantage of mongoose. 
However, what if I want a really small, simple and lightweight library that just validates a schema and **nothing else**? To use in, for example, an AWS lambda function.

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
```

## More documentation
Take a look at our wiki, on the right you'll find links to documention about every Schemy feature.