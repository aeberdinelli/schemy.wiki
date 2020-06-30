`Array` type validates the value is an Array. Then, if you also define the type of the elements, it checks all the elements are the correct type.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: []
    }
});
```

### Array of strings
Will fail if any of the elements inside the array is not a string.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: [String]
    }
});
```

### Array of numbers
Will fail if any of the elements inside the array is not a number.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: [Number]
    }
});
```