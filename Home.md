Schemy is a extremely simple, lightweight yet full featured schema validation library.

## ⬇ Install 
Install using `npm` or `yarn`:

- `npm install --save schemy`
- `yarn add schemy`

## 👨🏼‍💻 Usage
To define the schema just create a new Schemy instance. Check the complete documentation for more info below.

```javascript
const userSchema = new Schemy({
    email: { 
        type: String,
        required: true 
    },
    birthYear: {
        type: Number,
        min: 1980,
        max: 2010
    },
    id: {
        type: String
    }
});
```

## 🧩 Plugins
Schemy functionality can be extended with plugin. You can check our available plugins or find out how to create your own.
<table>
    <thead>
        <tr>
            <th>Plugin lists</th>
            <th>Develop</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/List-of-plugins" target="_blank">View all available plugins</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Using-plugins" target="_blank">Using plugins</a></td>
        </tr>
        <tr>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/List-of-plugins#localization" target="_blank">View all translation plugins</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Writing-a-plugin" target="_blank">Creating your plugin</a></td>
        </tr>
    </tbody>
</table>

## 📚 Documentation
This is the most update documentation source for Schemy.

<table>
    <thead>
        <tr>
            <th>Validation Methods</th>
            <th>Options</th>
            <th>Supported Types</th>
            <th>Build-in Validations</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Synchronous-validation" target="_blank">Synchronous validation</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Required" target="_blank">Required</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Dates" target="_blank">Date</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/uuid-v1" target="_blank">uuid/v1</a></td>
        </tr>
        <tr>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Async-validation#async-validation" target="_blank">Asynchronous validation</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Strict" target="_blank">Strict</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/String" target="_blank">String</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/uuid-v4" target="_blank">uuid/v4</a></td>
        </tr>
        <tr>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Async-validation#promisified-version" target="_blank">Promises</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Min-max-validations" target="_blank">Min</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/String#Regex" target="_blank">Regex</a></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Min-max-validations" target="_blank">Max</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Number" target="_blank">Number</a></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Custom-validations" target="_blank">Custom validations</a></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Array" target="_blank">Array</a></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td><a href="https://github.com/aeberdinelli/schemy/wiki/Function" target="_blank">Function</a></td>
            <td></td>
        </tr>
    </tbody>
</table>

<br><br>