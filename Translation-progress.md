Let's make foodsoft usable for people using a different language than German!
The focus is on branch [rails3](https://github.com/bennibu/foodsoft/tree/rails3). Some localisation/internationalisation is already present in [config/locales](https://github.com/bennibu/foodsoft/tree/rails3/config/locales), but most work still needs to be done. Issue [#84](https://github.com/bennibu/foodsoft/issues/84) contains a discussion about the work.

### Hints
* If you're not so technical, see step 2 and 3 below.
* To change the interface language to English, you may need to edit [application_controller.rb#147](https://github.com/bennibu/foodsoft/blob/rails3/app/controllers/application_controller.rb#L147) and change it to ```I18n.locale = :en```.

## 1 - Moving text out of code, into locales files.
**This step is fully done!**
Each line contains the directory, size and number of files present. When you start working on one, add your name. When you're done, please mark it as done. This helps us to coordinate and avoid double work. Let's work on [wvengen/foodsoft/rails3](https://github.com/wvengen/foodsoft/tree/rails3). If you want to contribute, [wvengen](https://github.com/wvengen) can give you commit rights.

Please see [[Translating Templates]] for information on how to get text into locales files.

* ```app/views/admin/base``` 8K, 1 file **(fsmanuel - done + controllers)**
* ```app/views/admin/ordergroups``` 32K, 7 files **(fsmanuel - done + controllers)**
* ```app/views/admin/users``` 32K, 7 files **(fsmanuel - done + controllerw)**
* ```app/views/admin/workgroups``` 32K, 7 files **(fsmanuel - done + controllers)**
* ```app/views/article_categories``` 20K, 4 files **(wvengen - done + controllers)**
* ```app/views/articles``` 72K, 17 files **(wvengen - done + controller)**
* ```app/views/deliveries``` 36K, 8 files **(wvengen - done + controller)**
* ```app/views/feedback``` 8K, 1 file **(fsmanuel - done + controllers)**
* ```app/views/finance``` 4K, 1 file **(fsmanuel - done)**
* ```app/views/finance/balancing``` 64K, 15 files **(fsmanuel done + controllers)**
* ```app/views/finance/financial_transactions``` 28K, 6 files **(fsmanuel done + controllers)**
* ```app/views/finance/group_order_articles``` 20K, 4 files **(fsmanuel done + controllers)**
* ```app/views/finance/invoices``` 32K, 7 files **(fsmanuel/wvengen done + controllers)**
* ```app/views/finance/order_articles``` 32K, 7 files **(fsmanuel/wvengen done + controllers)**
* ```app/views/finance/ordergroups``` 16K, 3 files **(fsmanuell done + controllers)**
* ```app/views/foodcoop``` 52K, 9 files **(wvengen - done + controller)**
* ```app/views/group_orders``` 52K, 10 files **(wvengen - done + controller)**
* ```app/views/home``` 28K, 6 files **(wvengen - done + controller)**
* ```app/views/invites``` 20K, 4 files **(wvengen - done + controller)**
* ```app/views/kaminari``` 32K, 7 files, **(done)** no texts
* ```app/views/layouts``` 24K, 5 files **(wvengen - done)** no controller
* ```app/views/login``` 16K, 3 files **(wvengen - done + controller)**
* ```app/views/mailer``` 36K, 8 files **(wvengen - done)** no controller
* ```app/views/messages``` 20K, 4 files **(wvengen - done + controller)**
* ```app/views/order_comments``` 16K, 3 files **(done)** no texts
* ```app/views/ordergroups``` 12K, 2 files **(wvengen - done)** no controller
* ```app/views/orders``` 40K, 9 files **(wvengen - done + controller)**
* ```app/views/pages``` 48K, 11 files **(wvengen - done + controller)**
* ```app/views/sessions``` 8K, 1 file **(wvengen - done + controller)**
* ```app/views/shared``` 64K, 14 files **(wvengen - done)** no controller
* ```app/views/stockit``` 20K, 4 files **(wvengen - done + controller)**
* ```app/views/stock_takings``` 36K, 8 files **(wvengen - done + controller)**
* ```app/views/suppliers``` 28K, 6 files **(wvengen - done + controller)**
* ```app/views/tasks``` 52K, 12 files **(wvengen - done + controller)**
* ```app/views/workgroups``` 12K, 2 files **(wvengen - done + controller)** (except some english table headings that probably aren't really used)
* ```config/navigation.rb``` 4K, 1 file **(wvengen - done)** no controller
* ```app/documents``` 20K, 4 files **(wvengen - done)** no controller
* ```helpers/``` 88K, 19 files **(wvengen - done)** (to ``<lang>.defaults.yml``)

## 2 - Translating the texts
When the text portions are gathered in locale files, it is possible to translate them. We can list them here when the previous step is done. You can just open the ```de.xxx.yml``` file (follow the 'de' link in the list below, press the "Raw" button in the top right, save it), translate it, save it as ```en.xxx.yml``` and send it to me. Please let me know on which you are working, so that no double work is done. If you get a 404 error on the "de" link, it means that one isn't ready yet. Refer to the list above (under 1) to see which are.

Please make sure that you keep spaces/tabs/whitespace as it is, because the software is sensitive to that.

Translating software is not always straightforward, please see [[Translation notes]].

If you know how to use git/Github, do feel free to just have a shot, keeping the list below updated. Do check that step 1 above was fully done before.

* ```defaults``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.defaults.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.defaults.yml), mostly done
* ```admin``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.admin.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.admin.yml) **(johanna/wvengen - done)**
* ```article_categories``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.article_categories.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.article_categories.yml) **(wvengen - done)**
* ```articles``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.articles.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.articles.yml) **(johanna/wvengen - done)**
* ```deliveries``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.deliveries.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.deliveries.yml)
* ```feedback``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.feedback.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.feedback.yml) **(johanna/wvengen - done)**
* ```finance``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.finance.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.finance.yml) **(johanna/wvengen - done)**
* ```foodcoop``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.foodcoop.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.foodcoop.yml) **(johanna/wvengen - done)**
* ```group_orders``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.group_orders.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.group_orders.yml) **(johanna/wvengen - done)**
* ```home``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.home.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.home.yml) **(johanna/wvengen - done)**
* ```invites``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.invites.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.invites.yml) **(johanna/wvengen - done)**
* ```layouts``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.layouts.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.layouts.yml) **(johanna/wvengen - done)**
* ```login``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.login.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.login.yml) **(johanna/wvengen - done)**
* ```mailer``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.mailer.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.mailer.yml) **(johanna/wvengen - done)**
* ```messages``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.messages.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.messages.yml) **(johanna/wvengen - done)**
* ```ordergroups``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.ordergroups.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.ordergroups.yml) **(johanna/wvengen - done)**
* ```orders``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.orders.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.orders.yml) **(johanna/wvengen - done)**
* ```pages``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.pages.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.pages.yml)
* ```sessions``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.sessions.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.sessions.yml) **(johanna/wvengen - done)**
* ```shared``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.shared.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.shared.yml) **(johanna/wvengen - done)**
* ```stockit``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.stockit.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.stockit.yml) **(johanna/wvengen - done)**
* ```stock_takings``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.stock_takings.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.stock_takings.yml) **(johanna/wvengen - done)**
* ```suppliers``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.suppliers.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.suppliers.yml) **(johanna/wvengen - done)**
* ```tasks``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.tasks.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.tasks.yml)
* ```workgroups``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.workgroups.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.workgroups.yml) **(johanna/wvengen - done)**
* ```simple_form``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.simple_form.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.simple_form.yml) **(johanna/wvengen - done)**
* ```navigation``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.navigation.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.navigation.yml)  **(johanna/wvengen - done)**
* ```documents``` [de](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.documents.yml) -> [en](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/en/en.documents.yml)  **(johanna/wvengen - done)**


## 3 - Checking the translations
Since the text portions are somewhat isolated in the file, it is probably a good idea to check the website, and go through them. There will probably be some things to clarify.