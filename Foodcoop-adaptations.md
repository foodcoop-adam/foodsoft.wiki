At [Foodcoop Amsterdam](http://www.foodcoop.nl/) we have some differences with the way things happen at the German sites using this software. This page is here to describe them, and track progress. There is another page for [[Deployment]] notes.

The version of foodsoft we're running is at [foodcoop-adam](https://github.com/foodcoops-adam/foodsoft/tree/foodcoop-adam). Changes we have with respect to [master](https://github.com/foodcoops/foodsoft/master) (at the time of writing):
* Public signup (branch [selfsignup](https://github.com/foodcoop-adam/foodsoft/tree/selfsignup))
* Online payments (branch [onlinepay](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay))
* Import from different file formats (branch [multiimport](https://github.com/foodcoop-adam/foodsoft/tree/multiimport))
* Rigorous user-interface changes (branch [uicleanup](https://github.com/foodcoop-adam/foodsoft/tree/uicleanup))
* Some other small changes - these changes MUST be documented here! (for foodcoop-adam-new, at the moment)
  * [0fa1800](https://github.com/foodcoop-adam/foodsoft/commit/0fa1800e9a958d4035d8ef452872fbec04e36115) hide admin navbar in payments too (because of merge uicleanup with onlinepay)
  * [ac01a30](https://github.com/foodcoop-adam/foodsoft/commit/ac01a305cdbf2fad1f243d5e1d86a4aa936868f6) translate dutch locale name
  * [5874a60](https://github.com/foodcoop-adam/foodsoft/commit/5874a60134fb3f91d26ae686153d1a65d252fbeb) include mollie iDEAL configuration for foodcoop
  * [fc82fd3](https://github.com/foodcoop-adam/foodsoft/commit/fc82fd3e2b52020748eb665883028fddfe715731) always create ordergroup with user
  * `foodcoop-adam-new` [0d48fce](https://github.com/foodcoop-adam/foodsoft/commit/0d48fce), [bcf33d9](https://github.com/foodcoop-adam/foodsoft/commit/bcf33d9) membership payment ui updates
  * `foodcoop-adam-new` [1e04806](https://github.com/foodcoop-adam/foodsoft/commit/1e04806) only show articles with nonzero quantities in group_order (plan to merge in other branch)
  * The file [README.md](https://github.com/foodcoop-adam/foodsoft/blob/foodcoop-adam/README.md)

To find out which commits are on foodcoop-adam, which aren't on other branches, make sure that you have all feature branches in your checkout of the repository, then run (see also [stackoverflow](http://stackoverflow.com/questions/1710894/using-git-show-all-commits-that-are-in-one-branch-but-not-the-others))

    for i in `git log --oneline --no-merges foodcoop-adam | cut -d' ' -f 1`; do
      git branch --contains "$i" | grep -q -v '\sfoodcoop-adam$' || git log -n1 --oneline $i;
    done

Please see [this document](https://docs.google.com/document/d/1RgnEOz-bds1fnwPOMhRbYHmwu62kZmQ2AJwppavBw8g/pub) as well.