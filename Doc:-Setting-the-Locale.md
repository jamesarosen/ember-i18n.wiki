## Setting the Locale

Set the default locale in config/environment.js:

```js
ENV.i18n = {
  defaultLocale: 'zh'
};
```

Override the default by setting `locale` on the `i18n` service:

```js
// app/routes/application.js

export default Ember.Route.extend({
  i18n: Ember.inject.service(),
  afterModel: function(user) {
    this.set('i18n.locale', user.get('locale'));
  }
});
```

Note: if you do this in an initializer and use FastBoot, you probably want to use an [instance-initializer](http://emberjs.com/blog/2015/05/13/ember-1-12-released.html#toc_instance-initializers):

```js
// app/instance-initializers/i18n.js

export default {
  name: 'i18n',
  initialize: function({ container }) {
    container.lookup('service:i18n').set('locale', calculateLocale());
  }
}

function calculateLocale() {
  // whatever you do to pick a locale for the user:
  return navigator.language || navigator.userLanguage || 'en-GB';
}
```