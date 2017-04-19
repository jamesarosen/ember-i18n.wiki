### `{{t}}` Helper

A simple translation:

```hbs
<h2>{{t "user.edit.title"}}</h2>
```

yields

```html
<h2>Edit User</h2>
```

Translating an attribute:

```hbs
<input name="email" placeholder={{t "login.email-placeholder"}}>
```

or an attribute inside an handlebars input:

```hbs
{{input name="email" placeholder=(t "login.email-placeholder")}}
```

yields

```html
<input name="email" placeholder="e.g. you@example.com">
```

A translation based on a bound key:

```hbs
<h2>{{t title_i18n_key}}</h2>
```

yields

```html
<h2>Add a user</h2>
```

if `component.title_i18n_key` is `'button.add_user.title'`. If it subsequently changes to `'user.edit.title'`, the HTML will become

```html
<h2>Edit User</h2>
```

A translation with interpolated values:

```hbs
<h2>{{t "user.followers.title" count="2"}}</h2>
```

yields

```html
<h2>All 2 Followers</h2>
```

Interpolated values can be bound:

```hbs
<h2>{{t "user.followers.title" count=user.followers.count}}</h2>
```

yields

```html
<h2>All 2 Followers</h2>
```

if `user.get('followers.count')` returns 2.

### Translation Computed Property Macro

`translationMacro` defines a computed property macro that makes it easy to define translated computed properties. For example,

```js
import { translationMacro as t } from "ember-i18n";

export default Ember.Component.extend({

  i18n: Ember.inject.service(),

  // A simple translation.
  title: t("user.edit.title"),

  followersCount: 1,

  // A translation with interpolations. This computed property
  // depends on `count` and will send `{ count: this.get('followersCount') }`
  // in to the translation.
  followersTitle: t("user.followers.title", { count: "followersCount" })

});
```

The first argument is the translation key. The second is a hash where the keys are interpolations in the translation and the values are paths to the values relative to this.

The macro relies on `this.get('i18n')` being the `service:i18n`. See [Doc: i18n Service](https://github.com/jamesarosen/ember-i18n/wiki/Doc:-i18n-Service) for more information on where it is available.

### `i18n.t`

If neither the helper nor the macro works for your use-case, you can use the i18n service directly:

```js
export default Ember.Component.extend({

  // The dependency on i18n.locale is important if you want the
  // translated value to be recomputed when the user changes their locale.
  title: Ember.computed('i18n.locale', 'user.isAdmin', function() {
    if (this.get('user.isAdmin')) {
      return this.get('i18n').t('admin.edit.title');
    } else {
      return this.get('i18n').t('user.edit.title');
    }
  })

});
```

Note that `i18n.t` returns an instance of `Ember.SafeString`, which is perfect for emitting to HTMLBars templates, but may not be what you want in other situations. In that case, you can convert it to a plain string via `'' + i18n.t('...')` or `i18n.t('...').toString()`:

```js
const i18n = this.get('i18n');
const tooltipText = i18n.t('my.tooltip');
this.set('tooltipText', '' + tooltipText);
```

### Fallback Keys

You can pass additional translation keys in an `Array` under the `default` key. They will be used, in order, if the primary translation is not found.

For example, given the translations
```js
{
  "puppies.cat": "kitty",
  "puppies.dog": "cub"
}
``` 

`i18n.t` will behave as follows:
```js
i18n.t('puppies.tiger', { default: 'puppies.cat' }) // => "kitty"
i18n.t('puppies.wolf', { default: ['puppies.fox', 'puppies.dog'] }) // => "cub"
i18n.t('puppies.ferret', { default: ['puppies.polecat'] }) // => "Translation Missing: puppet.ferret"
```

See also [the similar feature in Rails](http://guides.rubyonrails.org/i18n.html#defaults)

### Nesting Translations

You want to use a translated value in other translations. You may try to nest like this:

```js
"appname": "Application Name",
"welcome": "Welcome to {{t 'appname'}}",
"copyright": "Copyright 2015. {{t 'appname'}}"
```

This is possible, but not like that. The translation files shouldn't have handlebars logic (other than variable lookups), so you need to do it in two steps:

```hbs
{{t "welcome" appname=(t "appname")}}
{{t "copyright" appname=(t "appname")}}
```

```js
"appname": "Application Name",
"welcome": "Welcome to {{appname}}",
"copyright": "Copyright 2015. {{appname}}"
```