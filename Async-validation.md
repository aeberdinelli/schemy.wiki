## Async validation
You can use the static `validate` method which is async:

```javascript
// From v1.4.2 you can pass an object directly to validate method:
const someSchema = {
    name: {
        type: String
    }
};

const someSchemy = new Schemy({
    name: {
        type: String
    }
});

async function doStuff() {
    await Schemy.validate({name: 'Schemy'}, someSchema); // => true
    await Schemy.validate({name: 'Schemy'}, someSchemy); // => true
}
```

## Promisified version
Of course, schemy supports promise too:

```javascript
function doStuff() {
    Schemy
        .validate(input, someSchema)
        .then(ok => {})
        .catch(err => {})
}
```