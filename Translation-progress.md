Let's make foodsoft usable for people using a different language than German!
The focus is on branch [rails3](https://github.com/bennibu/foodsoft/tree/rails3). Some localisation/internationalisation is already present in [config/locales](https://github.com/bennibu/foodsoft/tree/rails3/config/locales), but most work still needs to be done. Issue [#84](https://github.com/bennibu/foodsoft/issues/84) contains a discussion about the work.

### Hints
* To change the interface language to English, you may need to edit [application_controller.rb#147](https://github.com/bennibu/foodsoft/blob/rails3/app/controllers/application_controller.rb#L147) and change it to ```I18n.locale = :en```.

## 1 - Moving text out of code, into locales files.
Each line contains the directory, size and number of files present. When you start working on one, add your name. When you're done, please mark it as done. This helps us to coordinate and avoid double work. Let's work on [wvengen/foodsoft/rails3](https://github.com/wvengen/foodsoft/tree/rails3). If you want to contribute, I can give you commit rights.

Please see [[Translating Templates]] for information on how to get text into locales files.

* ```app/views/admin/base``` 8K, 1 file **(fsmanuel - done)**
* ```app/views/admin/ordergroups``` 32K, 7 files **(fsmanuel - done)**
* ```app/views/admin/users``` 32K, 7 files **(fsmanuel - done)**
* ```app/views/admin/workgroups``` 32K, 7 files **(fsmanuel - done)**
* ```app/views/article_categories``` 20K, 4 files
* ```app/views/articles``` 72K, 17 files
* ```app/views/deliveries``` 36K, 8 files
* ```app/views/feedback``` 8K, 1 file
* ```app/views/finance``` 4K, 1 file
* ```app/views/finance/balancing``` 64K, 15 files
* ```app/views/finance/financial_transactions``` 28K, 6 files
* ```app/views/finance/group_order_articles``` 20K, 4 files
* ```app/views/finance/invoices``` 32K, 7 files
* ```app/views/finance/order_articles``` 32K, 7 files
* ```app/views/finance/ordergroups``` 16K, 3 files
* ```app/views/foodcoop``` 52K, 9 files
* ```app/views/group_orders``` 52K, 10 files
* ```app/views/home``` 28K, 6 files **(wvengen - done + controller)**
* ```app/views/invites``` 20K, 4 files **(wvengen - done + controller)**
* ```app/views/kaminari``` 32K, 7 files, **(done)** no texts
* ```app/views/layouts``` 24K, 5 files
* ```app/views/login``` 16K, 3 files
* ```app/views/mailer``` 36K, 8 files
* ```app/views/messages``` 20K, 4 files
* ```app/views/order_comments``` 16K, 3 files
* ```app/views/ordergroups``` 12K, 2 files
* ```app/views/orders``` 40K, 9 files
* ```app/views/pages``` 48K, 11 files
* ```app/views/sessions``` 8K, 1 file **(wvengen - done + controller)**
* ```app/views/shared``` 64K, 14 files
* ```app/views/stockit``` 20K, 4 files
* ```app/views/stock_takings``` 36K, 8 files
* ```app/views/suppliers``` 28K, 6 files
* ```app/views/tasks``` 52K, 12 files
* ```app/views/workgroups``` 12K, 2 files

## 2 - Translating the texts
When the text portions are gathered in locale files, it is possible to translate them. We can list them here when the previous step is done.

## 3 - Checking the translations
Since the text portions are somewhat isolated in the file, it is probably a good idea to check the website, and go through them. There will probably be some things to clarify.