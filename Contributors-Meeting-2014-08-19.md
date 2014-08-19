# Ember-I118n Contributors Meeting 2014-08-19

## Agenda

 * `I18N_TRANSLATE_HELPER_SPAN`
 * Observers on translation data
 * CLDR.js
 * Broccoli
 * ES6
 * Number, Date, and Time formatting
 * Language Packs
 * Ember-CLI, generators, scaffolding, initializer
 * Docs on populating `Ember.I18n.translations`
 * Containerization, translation lookup

## `{{t}}` helper

 * use `registerBoundHelper`
 * not use `<span>` or any other tags
 * bound keys
    * `{{t "message" user.type "welcome"}}` ("varargs")
    * = `{{t "message.admin.welcome"}}`
    * `{{t (concat "message" user.type "welcome")}}` ("subexpression")
    * emblem: `t message.welcome`
    * emblem `your-component`
 * rename to dasherized, e.g. `i18n-t`, to support migration to custom element? (maybe v4)

## Changing Locale

 * `{{t}}`
    * add observers on `Em.I18n.translations`
    * performance?
    * enable with global flag?
    * enable with "live" flag to helper or separate helper?
    * use a `localeChanged` event on `Em.I18n`?
 * what to do for `I18n.t('foo')`
    * shortcut for `.property('Em.I18n.translations')`?
    * computed property macro?

## CLDR.js
 * Does everyone use `pluralForm`?
 * export a tree of optional ES6/CJS/AMD files
 * how to get data
    * continue manual entry
    * get from CLDR API -- http://i18ndata.appspot.com/cldr/supplemental/plurals/plurals/uk?action=browse&depth=1 (how to parse?)
    * get from Google's Closure Compiler

## Repo Structure
 * ember-i18n/ember-i18n
 * ember-i18n/cli-support

## Containerization
 * get rid of global
 * register equivalents of
    * `Ember.I18n` itself, for `on('missing')`
    * `Ember.I18n.translations`
    * `Ember.I18n.TranslateableAttributes`
    * `Ember.I18n.TranslateableProperties`
    * `Ember.I18n.compile`
 * helpers use container to do lookups
 * new type: `container.lookup("translation:message.title")`
