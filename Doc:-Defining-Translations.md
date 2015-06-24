## Defining Translations

Put translation files in `app/locales/[locale]/translations.js`. Each file should export an object. If the values are `Function`s, they will be used as-is. If they are `String`s, they will first be compiled using `util:i18n/compile-translation`. A default Handlebars-like implementation is provided. See [Recipe: Overriding Translation Compiler](https://github.com/jamesarosen/ember-i18n/wiki/Doc%3A-Overriding-Translation-Compiler) for more information on overriding the compiler.

For example,

```js
export default {
  'user.edit.title': 'Edit User',
  'user.followers.title.one': 'One Follower',
  'user.followers.title.other': 'All {{count}} Followers',

  // nested objects work just like dotted keys
  'button': {
    'add_user': {
      'title': 'Add a user',
      'text': 'Add',
      'disabled': 'Saving...'
    }
  }
};
```

The locale generator will generate a new translations file for you:

```sh
$ ember generate locale es
```