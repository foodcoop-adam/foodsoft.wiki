Adapting software for multiple languages consists of three areas:

1. **Internationalisation** (i18n) - adding support in the software to lookup texts. This is mostly a programmer's job.
3. **Translation** - translating texts and phrases to different languages. This is a translator's job.
2. **Localisation** (l10n) - supporting different number formats, currencies, date representations, etc.

## Translators
You can work on translations using [localeapp](http://www.localeapp.com/) in [project 4867](http://www.localeapp.com/projects/4867) ([sign up](http://www.localeapp.com/users/sign_up) to edit). Translation updates from localeapp become almost immediately visible on a [special foodsoft installation](https://foodsoft-translation.herokuapp.com/) - you might need to wait a couple of seconds and reload to see your changes. Login with `admin`/`secret`.

Translating software can be tricky, as texts are often very short, sometimes with an unclear context. Please read the [translation notes](Translation-notes), and feel free to add to them.

## Developers
Translations live in the files `config/locales/:lang.yml`. For some hints on moving from texts in templates to internationalized texts, please see [translating templates](Translating-Templates).

When adding a translation, please add them to localeapp too. This can be done by adding the keys manually (using `localeapp` or the web interface), or re-importing the whole file (but DO CHECK that you don't overwrite updated translations in localeapp!!!). Then pull changes so that the files contain what is returned from localeapp, which may have different whitespace and such than your edit. We'd like to keep it clean.

We're discussing about details on doing that [on our mailing list](http://foodsoft.51229.x6.nabble.com/Workflow-of-translations-if-adding-text-to-views-td58.html). **TODO** this need to be smoothed out in a no-fail step-by-step flow

## Foodsoft translation instance
To aid translators, a foodsoft instance for translators is setup on [heroku](http://www.heroku.com/). At the moment this needs to be updated manually. From a clean tree, run `LOCALEAPP_KEY=1234567890abcdef script/heroku_deploy`. After some time, the instance is created/upated. See [script/heroku_deploy](https://github.com/foodcoops/foodsoft/blob/master/script/heroku_deploy) more more variables that can be set.

## Local foodcoop-specific translations
Foodcoops may use a slightly modified version of foodsoft. They need their own localeapp project and heroku app.
* **foodcoop-adam** - [localeapp#4601](http://www.localeapp.com/projects/4601), [foodsoft-translation.herokuapp.com](http://foodsoft-translation.herokuapp.com) (login with `admin`/`secret`)


## Related links
* Issues: [#84](https://github.com/foodcoops/foodsoft/issues/84) on i18n and English, [#31](https://github.com/foodcoops/foodsoft/issues/31) on cleaning i18n [wvengen/#1](https://github.com/wvengen/foodsoft/issues/1) on Dutch
* [[Translation-notes]] and [[Translating-Templates]]
* In old versions of foodsoft, the current language can be changed in application_controller.rb#147 (`I18n.locale = :en`).