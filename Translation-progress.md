Let's make foodsoft usable for people using a different language than German!
The focus is on branch [rails3](https://github.com/bennibu/foodsoft/tree/rails3). Some localisation/internationalisation is already present in [config/locales](https://github.com/bennibu/foodsoft/tree/rails3/config/locales), but most work still needs to be done. Issue [#84](https://github.com/bennibu/foodsoft/issues/84) contains a discussion about the work.

### Hints
* To change the interface language to English, you may need to edit [application_controller.rb#147](https://github.com/bennibu/foodsoft/blob/rails3/app/controllers/application_controller.rb#L147) and change it to ```I18n.locale = :en```.

## 1 - Moving text out of code, into locales files.
**This step is fully done!**
This has been worked on in [wvengen/foodsoft/rails3](https://github.com/wvengen/foodsoft/tree/rails3). If you want to contribute, [wvengen](https://github.com/wvengen) can give you commit rights.

Please see [[Translating Templates]] for information on how to get text into locales files.

## 2 - Translating the texts
**This step is fully done!**
When the text portions are gathered in locale files, it is possible to translate them. We can list them here when the previous step is done. You can just open the ```de.xxx.yml``` file (follow the 'de' link in the list below, press the "Raw" button in the top right, save it), translate it, save it as ```en.xxx.yml``` and send it to me. Please let me know on which you are working, so that no double work is done. If you get a 404 error on the "de" link, it means that one isn't ready yet. Refer to the list above (under 1) to see which are.

Please make sure that you keep spaces/tabs/whitespace as it is, because the software is sensitive to that.

Translating software is not always straightforward, please see [[Translation notes]].

## 3 - Checking the translations
Since the text portions are somewhat isolated in the file, it is probably a good idea to check the website, and go through them. There will probably be some things to clarify.