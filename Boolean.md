Boolean checks that the element is of the native boolean type.

## Example
```javascript
const schema = new Schemy({
    element: {
        type: Boolean
    }
});

schema.validate({type: true}); // => true
schema.validate({type: -1}); // => false