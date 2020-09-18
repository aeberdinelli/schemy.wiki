## Using a plugin
Keep in mind, this requires Schemy **v1.6.0 or newer**. <br />

* To use a plugin, first you need to install it with npm: `npm install --save <plugin name>`. <br />
* Then import it in your project, for example here we translate schemy messages with the [spanish plugin](https://github.com/aeberdinelli/schemy-translations-spanish):

```javascript
const Schemy = require('schemy');
const SchemyTranslationsSpanish = require('schemy-translations-spanish');

Schemy.extend(SchemyTranslationsSpanish);
```

## Using multiple plugins
You can call `Schemy.extend` as many times as you need.

```javascript
const Schemy = require('schemy');
const SchemyTranslationsSpanish = require('schemy-translations-spanish');
const SomeCoolSchemyFeature = require('schemy-cool-feature');

Schemy.extend(SchemyTranslationsSpanish);
Schemy.extend(SomeCoolSchemyFeature);
```

Or if you prefer, you can pass an array of plugins to the extend method:

```javascript
const Schemy = require('schemy');
const SchemyTranslationsSpanish = require('schemy-translations-spanish');
const SomeCoolSchemyFeature = require('schemy-cool-feature');

Schemy.extend([SchemyTranslationsSpanish, SomeCoolSchemyFeature]);
```

## Full example
Once you extended Schemy with the desired funcionality, you can just use it as usual:

```javascript
const Schemy = require('schemy');
const SchemyTranslationsSpanish = require('schemy-translations-spanish');

Schemy.extend(SchemyTranslationsSpanish);

const schema = new Schemy({
    title: String
});

schema.validate({ title: 1 });
schema.getValidationErrors(); // => [ 'La propiedad title es de tipo number, se esperaba string' ]
```