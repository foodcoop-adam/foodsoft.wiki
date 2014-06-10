At [Foodcoop Amsterdam](http://www.foodcoop.nl/) we have some differences with the way things happen at the German sites using this software. This page is here to describe them, and track progress. There is another page for [[Deployment]] notes.

The version of foodsoft we're running is at [foodcoop-adam](https://github.com/foodcoops-adam/foodsoft). Changes we have with respect to [upstream](https://github.com/foodcoops/foodsoft/master) (at the time of writing):
* A number of plugins in `lib/foodsoft_`
* ~~Import from different file formats (branch [multiimport](https://github.com/foodcoop-adam/foodsoft/tree/multiimport))~~ (currently not present)
* Rigorous user-interface changes
* Custom navigation bar, hidden for non-admin tasks
* A lot of other big and small changes

My goal is to merge all of this into upstream, with configurable options when applicable.

To find out which commits are on master that aren't on other branches, make sure that you have all feature branches in your checkout of the repository, then run (see also [stackoverflow](http://stackoverflow.com/questions/1710894/using-git-show-all-commits-that-are-in-one-branch-but-not-the-others))

    for i in `git log --oneline --no-merges master | cut -d' ' -f 1`; do
      git branch --contains "$i" | grep -q -v '\smaster$' || git log -n1 --oneline $i;
    done

Please see [this document](https://docs.google.com/document/d/1RgnEOz-bds1fnwPOMhRbYHmwu62kZmQ2AJwppavBw8g/pub) as well.