`uuid/v4` validates the value is a String, and matches a regex for a uuid/v4 type id.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: 'uuid/v4'
    }
});
```