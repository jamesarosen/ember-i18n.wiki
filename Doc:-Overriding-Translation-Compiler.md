## Overriding the Compiler

You can override the compiler by defining `util:i18n/compile-translation`. For example, if your translation templates use `%{}` to indicate an interpolation, you might do

```js
// app/utils/i18n/compile-translation.js

const interp = /%\{([^\}]+)\}/g;
const escape = Ember.Handlebars.Utils.escapeExpression;
const get = Ember.get;

export default function compile(template) {
  return function(context) {
    return template
      .replace(interp, function(i, match) {
        return escape(get(context, match));
      });
  };
}
```