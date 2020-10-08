`Function` validates the value is a function

```javascript
const Schemy = require('schemy');

const Example = new Schemy({
    callback: {
        type: Function
    }
});

// This should validate true
Example.validate({
    callback: function() {
        console.log('Callback');
    }
});
```