Maintainers of the foodcoops/foodsoft repository are responsible for handling contributions. When a pull request is submitted, a maintainer reviews the changes (see [[Developing Guidelines]]).

Because we use localeapp to manage translations, maintainers need to take some care when merging - so that translations end up in localeapp, and they don't overwrite work that translators may have done. The following steps can help here - let's consider maintainer Molly.

1. Molly **reviews** the pull request. If she, for example, finds plain-text that needs to be i18n-ised, she comments on the pull request and asks Devon to add some changes.
2. When the pull is ready for inclusion into foodcoops/foodsoft, she makes sure that there is no difference between localeapp and the source tree **localeapp = source tree**
 1. She checks out master from foodcoops/foodsoft
 2. She does a `localeapp pull` (or perhaps `localeapp update`) to get the latest localeapp changes
 3. If there is any difference (`git diff` shows anything), she reviews the changes and commits them.
 4. Now localeapp and the source tree have the same idea about texts.
3. Molly **merges** the pull request into master.
4. Molly pushes changed locale files (at the very least the English one) **to localeapp** using `localeapp push`
5. Molly makes makes sure pulling translations from localeapp result in same files as in source tree **localeapp = source tree**
  1. Molly retrieves the locale files from localeapp using `localeapp pull`
  2. If there is any difference (`git diff` shows anything), she checks that those are syntactic changes and commits them with commit message "fixup localeap roundtrip".

This makes sure that translation changes from localeapp are clearly distinguishable from merges. See also [this mailing list thread](http://foodsoft.51229.x6.nabble.com/Workflow-of-translations-if-adding-text-to-views-td58.html#none). Perhaps we can someday have a rake task or scripts to do this automatically.