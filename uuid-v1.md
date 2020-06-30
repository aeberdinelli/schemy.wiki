`uuid/v1` validates the value is a String, and matches a regex for a uuid/v1 type id.

```javascript
const Schema = require('schemy');

const Example = new Schema({
    data: {
        type: 'uuid/v1'
    }
});
```

### Regex
We validate agains the following regex:
- `/([a-z0-9]){8}-([a-z0-9]){4}-([a-z0-9]{4})-([a-z0-9]{4})-([a-z0-9]{12})/`