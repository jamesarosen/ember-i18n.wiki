## Translating Text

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
<input name="email" placeholder="{{t 'email.placeholder'}}">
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

If the neither the helper nor the macro works for your use-case, you can use the i18n service directly:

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