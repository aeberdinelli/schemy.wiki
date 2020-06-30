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