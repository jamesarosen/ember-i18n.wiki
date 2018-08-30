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
    let i18n = container.lookup('service:i18n');
    
    i18n.set('locale', calculateLocale(i18n.get('locales')));
  }
}

function calculateLocale(locales) {
  // whatever you do to pick a locale for the user:
  const language = navigator.languages[0] || navigator.language || navigator.userLanguage;

  return  locales.includes(language.toLowerCase()) ? language : 'en-GB';
}
```

Note: after deprecation of [container](https://www.emberjs.com/deprecations/v2.x/#toc_ember-applicationinstance-container), to make it work on Ember >= 3.3, you will need to replace: 

```js
  initialize: function({ container }) {
    let i18n = container.lookup('service:i18n');
```

By:

```js
  initialize: function(appInstance) {
    let i18n = appInstance.lookup('service:i18n');
```