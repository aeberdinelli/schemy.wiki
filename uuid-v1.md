`uuid/v1` validates the value is a String, and matches a regex for a uuid/v1 type id.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: 'uuid/v1'
    }
});
```