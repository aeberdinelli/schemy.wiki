## Custom validations
You can add custom validations to your schema and they will be executed after all build-in validations in Schemy. Your custom validation method should return true if success, and false if fails. 

```javascript
const Schemy = require('schemy');

// This example validates that name starts with an uppercase letter
const schema = new Schemy({
    name: {
        type: String,
        custom: (value) => /^[A-Z]$/.test(value.substr(0,1))
    }
});

schema.validate({name: 'alan'}); // => false
schema.getValidationErrors(); // => [ 'Custom validation failed for property name' ]
```

## Custom messages
If you return a string in your validation method, it will fail validation and add your message to the validation output.

```javascript
const Schemy = require('schemy');

// This example validates that name starts with an uppercase letter
const schema = new Schemy({
    name: {
        type: String,
        custom: function(value) {
            if (!/^[A-Z]$/.test(value.substr(0,1))) {
                return 'Name must start with an uppercase letter';
            }

            return true;
        }
    }
});

schema.validate({name: 'alan'}); // => false
schema.getValidationErrors(); // => [ 'Name must start with an uppercase letter' ]
```