If you're coming from [dockyard/ember-cli-i18n](https://github.com/dockyard/ember-cli-i18n), the following list may be helpful. It's not necessarily comprehensive. If you find other changes, please add them here.

 1. for each language you support, move `app/locales/xy.js` to `app/locales/xy/translations.js`
 1. to set the default locale, in `config/environment.js`, set `ENV.i18n = { defaultLocale: 'xy' };`
 1. if you set the locale in an initializer, do `container.lookup('service:i18n').set('locale', 'yz');`
 1. change interpolations from ordered to named -- both in the template strings and in the invocations. Alternatively, see [Doc: Translation Compiler](https://github.com/jamesarosen/ember-i18n/wiki/Doc:-Translation-Compiler) for information about overriding the default compiler.
 1. in app code, inject `service:i18n` in any models, controllers, components, routes, and other objects that need translations: `i18n: Ember.inject.service()`
 1. in app code, change `container.lookup('utils:t')('some.key')` to `this.get('i18n').t('some.key')`
