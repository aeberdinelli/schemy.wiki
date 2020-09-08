## Async validation
You can use the static `validate` method which is async:

```javascript
async function doStuff() {
    await Schemy.validate(input, someSchema);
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