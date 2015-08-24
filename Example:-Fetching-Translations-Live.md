In this example, we create a `TranslationsFetcherService` and use it to load the translations at runtime. It uses [ic-ajax](https://github.com/instructure/ic-ajax) to do the AJAX lookup in an Ember-safe manner. It assumes you have an API endpoint, `GET /my/api/translations.json`, whose response looks like

```json
{
  "en": { "welcome.message": "Hello" },
  "es": { "welcome.message": "Hola" }
}
```

```js
// app/services/translations-fetcher.js
import Ember from "ember";
import { request } from "ic-ajax";
const { Service, keys, inject } = Ember;

const PATH = '/my/api/translations.json';

export default Service.extend({
  i18n: inject.service(),

  fetch() {
    return request(PATH).then(this._addTranslations.bind(this));
  },

  _addTranslations(json) {
    const i18n = this.get('i18n');

    keys(json).forEach(function(locale) {
      i18n.addTranslations(locale, json[locale]);
    });
  }
});
```

Then we use the `beforeModel` hook in `ApplicationRoute` to load the translations before anything else happens in the route:

```js
// app/application/route.js
// app/services/tranlations-fetcher.js
import Ember from "ember";
const { Route, inject } = Ember;

export default Route.extend({
  translationsFetcher: inject.service(),

  beforeModel: function() {
    return this.get('translationsFetcher').fetch();
  }
});
```