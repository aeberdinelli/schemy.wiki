`uuid/v1` validates the value is a String, and matches a regex for a uuid/v1 type id.

```javascript
const Schemy = require('schemy');

const Example = new Schemy({
    data: {
        type: 'uuid/v1'
    }
});
```

### Regex
It validates against this regex internally:
- `/([a-z0-9]){8}-([a-z0-9]){4}-([a-z0-9]{4})-([a-z0-9]{4})-([a-z0-9]{12})/`