`Date` type validates that the value is a valid date format. <br /> 
It supports date in milliseconds since January 1, 1970, 00:00:00 UTC just like `Date.now()` returns. And of course, string values like `01 Jan 1970 00:00:00 GMT`

```javascript
const Schema = require('schemy');

const Example = new Schema({
    date: {
        type: Date
    }
});
```

Here are some valid values for date type:
```javascript
Example.validate({
    date: Date.now()
}); // true

Example.validate({
    date: '01 Jan 1970 00:00:00 GMT'
}); // true

Example.validate({
    date: 1599532032000
}); // true
```