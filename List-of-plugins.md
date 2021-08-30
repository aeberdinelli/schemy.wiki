Here's a full list of plugins with official support

## Extensions 
This kind of plugins adds or modifies Schemy features.

### Reference support
Reference properties within the schema using a new method `Schemy.$ref()`. 

```javascript
new Schemy({
    password: String,
    confirm: Schemy.$ref('password'), // password and confirm must match
    maxItems: Number,
    items: {
        type: [String],
        max: Schemy.$ref('maxItems')
    }
});
```

- [Repository ↗](https://github.com/aeberdinelli/schemy-reference-support)
- [Download ↗](https://www.npmjs.com/package/schemy-reference-support)

### Child settings
Allow using settings in child schemas without creating a Schemy instance separately. 

```javascript
new Schemy({
    child: {
        schema: {
            name: String
        },
        settings: {
            // This will make `child` property strict ignoring the parent settings
            strict: true 
        }
    }
}, { strict: false });
```

- [Repository ↗](https://github.com/aeberdinelli/schemy-child-settings)
- [Download ↗](https://www.npmjs.com/package/schemy-child-settings)
<br />

## Localization 
Use localization plugins to translate Schemy to your language of choice.

### 🇪🇸 Spanish
Translate Schemy messages to Spanish.

- [Repository ↗](https://github.com/aeberdinelli/schemy-translations-spanish)
- [Download ↗](https://www.npmjs.com/package/schemy-translations-spanish)