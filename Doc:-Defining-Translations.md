## Defining Translations

Put translation files in `app/locales/[locale]/translations.js`. Each file should export an object. If the values are `Function`s, they will be used as-is. If they are `String`s, they will first be compiled using `util:i18n/compile-translation`. A default Handlebars-like implementation is provided. See [Overriding the Translation Compiler](https://github.com/jamesarosen/ember-i18n/wiki/Doc%3A-Translation-Compiler#overriding-the-compiler) for information on how to use a custom translation format.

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

### Defining Translations at Runtime

If you have a translations API (so you can manage them across apps centrally or so you can deliver only the translations you need), you can add new translations at runtime via the `service:i18n`:

```js
this.get('i18n').addTranslations('en', {
  'user.profile.gravatar.help': 'Manage your avatar at gravatar.com.'
});
```