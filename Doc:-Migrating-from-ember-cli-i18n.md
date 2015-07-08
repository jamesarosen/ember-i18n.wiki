If you're coming from [dockyard/ember-cli-i18n](github.com/dockyard/ember-cli-i18n), the following list may be helpful. It's not necessarily comprehensive. If you find other changes, please add them here.

 1. for each language you support, move `app/locales/xy.js` to `app/locales/xy/translations.js`
 1. in `config/environment.js`, set `ENV.i18n = { defaultLocale: 'xy' };`
 1. in an initializer, do `container.lookup('service:i18n').set('locale', 'yz');`
 1. change interpolations from ordered to named
 1. in app code, inject `service:i18n` in any models, controllers, components, routes, and other objects that need translations: `i18n: Ember.inject.service()`
 1. in app code, change `container.lookup('utils:t')('some.key')` to `this.get('i18n').t('some.key')`
