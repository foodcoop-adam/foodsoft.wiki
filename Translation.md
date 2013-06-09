Adapting software for multiple languages consists of three areas:

1. **Internationalisation** (i18n) - adding support in the software to lookup texts. This is mostly a programmer's job.
3. **Translation** - translating texts and phrases to different languages. This is a translator's job.
2. **Localisation** (l10n) - supporting different number formats, currencies, date representations, etc.

## Translators
You can work on translations using [localeapp](http://www.localeapp.com/) in [project 4867](http://www.localeapp.com/projects/4867) ([sign up](http://www.localeapp.com/users/sign_up) to edit). We're working on adding a special foodsoft installation for translation where these changes are immediately visible.

Translating software can be tricky, as texts are often very short, sometimes with an unclear context. Please read the [hints](https://github.com/foodcoops/foodsoft/wiki/Translation-notes), and feel free to add to them.

## Developers
Translations live in the files `config/locales/:lang/:lang.:component.yml`, split mostly by view (controller and model are put in there too, apart from some cases which get their own file or are put in 'defaults'). There are some [basic notes on i18n](https://github.com/bennibu/foodsoft/wiki/Translating-templates).

As we keep our translations in separate files, and localeapp only returns a single file, we need to split them accordingly before they can be merged into the repository. This is pending.

## Foodsoft translation instance
To aid translators, a foodsoft instance for translators is setup on [heroku](http://www.heroku.com/).
(TODO expand this, incl. the launch and update script)

## Local foodcoop-specific translations
Foodcoops may use a slightly modified version of foodsoft. They need their own localeapp project and heroku app.
* **foodcoop-adam** - [localeapp#4601](http://www.localeapp.com/projects/4601), [foodsoft-translation.herokuapp.com](http://foodsoft-translation.herokuapp.com) (login with `admin`/`secret`)


## Related links
* Issues: [bennibu/#84](https://github.com/foodcoops/foodsoft/issues/84) on i18n and English, [wvengen/#1](https://github.com/wvengen/foodsoft/issues/1) on Dutch
* Foodsoft [translation notes](https://github.com/foodcoops/foodsoft/wiki/Translation-notes) 