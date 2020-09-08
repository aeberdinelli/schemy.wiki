`uuid/v4` validates the value is a String, and matches a regex for a uuid/v4 type id.

```javascript
const Schemy = require('schemy');

const Example = new Schemy({
    data: {
        type: 'uuid/v4'
    }
});
```

### Regex
Internally, it validates against the following regex:
- `/^[0-9A-F]{8}-[0-9A-F]{4}-4[0-9A-F]{3}-[89AB][0-9A-F]{3}-[0-9A-F]{12}$/i`