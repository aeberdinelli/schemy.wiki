All properties in Schemy are optional, unless you specify otherwise.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: String,
        required: true
    }
});
```

You can also specify your property as required, and validate the type as well in a simplified way:

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: String
});
```