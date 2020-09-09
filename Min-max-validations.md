## String
For strings, you can use min to validate minimum string length and max for maximum length. And of course you can combine them.

### Min
```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    description: {
        type: String,
        min: 100
    }
});
```

### Max
```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    description: {
        type: String,
        min: 100,
        max: 150
    }
});
```

## Number
Min/max works for numbers too. And you can combine them to validate against a specific rage.

### Min
```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    age: {
        type: Number,
        min: 18
    }
});
```

### Max
```javascript
const Schemy = require('schemy');

const schema = new Schemy({
    age: {
        type: Number,
        min: 18,
        max: 100
    }
});
```