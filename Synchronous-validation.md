Every schema created with schemy comes with it's `.validate()` method, which is synchronous:

```javascript
const schema = new Schemy({
    title: {
        type: String
    }
});

const data = {title: 'Schemy'};

// Validate first
schema.validate(data);

// Do something else with the data
console.log(data.title);
```