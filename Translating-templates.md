## Basic

Each subdirectory of ```app``` gets its own ```de.xxx.yml``` file in ```config/locales/de``` (please see [existing files](https://github.com/wvengen/foodsoft/tree/rails3/config/locales/de) for a starting point). All German strings need to be changed, e.g. in the file [app/views/home/_start_nav.haml](https://github.com/bennibu/foodsoft/blob/rails3/app/views/home/_start_nav.haml)

     %h3 Direkt zu ...

was changed to

     %h3= t '.title'
   
The ```=``` lets the remainder of the line be parsed as code. The ```t()``` function takes care of translation, and it argument ```'.title'``` is an identifier. Since it starts with a ```.```, Ruby on Rails prepends view directory and simplified filename in addition to the locale, so that the full identifier becomes ```de.home.start_nav```. This is put into [config/locales/de/de.home.yml](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.home.yml#L33).


## In a command

When there is a more complex command on the line, the function call needs to have brackets. E.g.

    %li= link_to "Mitglieder", foodcoop_users_path

was changed to

    %li= link_to t('.members'), foodcoop_users_path

The brackets are required so that the parser knows that ```foodcoop_users_path``` belongs to ```link_to()``` (and not to ```t()```).


## Arguments

Another issue is when code appears in the text. To separate code from text, it is better to put that in an argument than inside the translation. For example

    %small (Letzte Aktualisierung ist #{distance_of_time_in_words(Time.now, current_user.ordergroup.account_updated)} her)

was changed to

    %small= t '.my_ordergroup.last_update', when: distance_of_time_in_words(Time.now, current_user.ordergroup.account_updated)

The corresponding text in in the locale file was set to ```Letzte Aktualisiering ist %{when} her```. Note the use of the percent sign to reference the variable given on the ```t()``` command.


## On quotes

Most of the time it is sensible to use quotes in the locales files. Any special characters in YAML files will then be treated properly. This may, however, put html code (like a ```span```) in the translated text. If this is not acceptable, for example as the value of an ```input``` field or ```textarea```, do not use quotes around the text. One example can be found in [ordergroup.html.haml](https://github.com/wvengen/foodsoft/blob/2b11549d33b1085b61497d8022274919fa8d058a/app/views/home/ordergroup.html.haml#L24) and its [translation](https://github.com/wvengen/foodsoft/blob/2b11549d33b1085b61497d8022274919fa8d058a/config/locales/de/de.home.yml#L67).


## Newlines in emails

Some templates are for email messages. By default, the yaml template system ignores empty lines (which makes sense for web pages), but for emails they are important. To keep those, start the text with a ```|``` sign, like [de.mailer.yml](https://github.com/wvengen/foodsoft/blob/rails3/config/locales/de/de.mailer.yml#L12):

    text: |
      Hallo!

      %{user} <%{mail}> hat dich in die Gruppe "%{group}" eingeladen.
      Um die Einladung anzunehmen und der Foodcoop beizutreten, gehe zu: %{link}
      Dieser Link kann nur einmal aufgerufen werden und ist nur bis %{expires} gültig.
        
      Grüße sendet die Foodsoft!


## HTML Escaping

You can skip this section at first, and come back when you find yourself wanting to put HTML inside a translation.

The HAML template parser tries to be safe and escape text to HTML entities when needed. Sometimes this is not desired, however. If the strings from our locales files have no variables that may contain user input, they are safe anyway and we can print them raw by using ```!=``` instead of ```=```. An example can be found in passing a link to a translation in [sessions/new.html.haml](https://github.com/wvengen/foodsoft/blob/0c09696b2ca76eb400e687896f166e0bb35208e8/app/views/sessions/new.html.haml#L11) ([translation](https://github.com/wvengen/foodsoft/blob/0c09696b2ca76eb400e687896f166e0bb35208e8/config/locales/de/de.sessions.yml)), where

    Achtung, Cookies und Javascript müssen aktiviert sein!
    = link_to "NoScript", "http://noscript.net/"
    bitte abschalten.

was changed to

    != t '.nojs', link: link_to(t('.noscript'), "http://noscript.net/")

Here two translation texts were used:

    nojs: 'Achtung, Cookies und Javascript müssen aktiviert sein! %{link} bitte abschalten.'
    noscript: 'NoScript'

Since ```link_to()``` returns html code, it should not be escaped. Still we want to include it in the ```.nojs``` translation, since different languages may have a different word order. As all the inputs here (```%{link}```) are completely fixed, it is safe to print it raw using ```!=```.

A more beautiful way to do this may be the use of ```html_safe```. I'll demonstrate that with a translation consisting of multiple paragraphs of text in [_modal_form.html.haml](https://github.com/wvengen/foodsoft/blob/034f6a8f5c079bc00e9f155ff1672fbf0b42a970/app/views/invites/_modal_form.html.haml#L6) ([translation](https://github.com/wvengen/foodsoft/blob/034f6a8f5c079bc00e9f155ff1672fbf0b42a970/config/locales/de/de.invites.yml#L9)):

    %p
      Hier kannst du eine Person in die Gruppe
      %b=h @invite.group.name
      einladen, die noch nicht Mitglied der Foodcoop ist.
      %br/
      Die Person ist dann nach erstmaliger Anmeldung automatisch Mitglied dieser Gruppe.

was changed to just

    = t('.body', group: @invite.group.name).html_safe

so that the translator can decide how to order the paragraphs. Here the translation was put into paragraphs, and the group name was made bold using html:

    body:
      <p>Hier kannst du eine Person in die Gruppe <b>%{group}</b> einladen, die noch nicht Mitglied der Foodcoop ist.</p>
      <p>Die Person ist dann nach erstmaliger Anmeldung automatisch Mitglied dieser Gruppe.</p>


I hope this is enough to get you going! And please feel free to expand this.
