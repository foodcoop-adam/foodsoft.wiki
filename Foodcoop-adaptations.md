[FoodCoopNL](http://www.foodcoop.nl/)'s fork of Foodsoft has quite some differences with the way things happen upstream. This page is here to describe them, and track progress. There is another page for [[Deployment]] notes.

Non-exhaustive list of changes:
* New plugins in `lib/foodsoft_`
* Rigorous user-interface changes
* Custom navigation bar, hidden for non-admin tasks
* Signup functionality (in addition to invitation), with automatic creation of ordergroup (branch `feature/plugin_signup`)
* Allow to edit ordergroup in user form (branch `feature/edit_ordergroup_with_user`)
* Admins can send invitations to multiple members at once (branch `feature/bulk_invite`)
* Expansion of some variables in footer and configurable texts
* Margin can be configured per group (branch `feature/group_markup`; see also [foodcoops#289](https://github.com/foodcoops/foodsoft/issues/289))
* Order can be sent directly to supplier on closing (branch `feature/mailsupplier`)
* Use fixed from address (for DMARC compliance) + mail refactor (branch `feature/fixed_mail_from`)
* (Use of select2 for more dropdowns, not so important)

Branch `feature-group_order_ajax-adam` has additionally:
* Totally redesigned member ordering, where suppliers from all suppliers are presented by category.
* Payorder plugin, with shopping-cart-like functionality
* Maximum order quantity for articles
* Hierarchical categories (branch `feature/nested_categories`)

Branches mentioned are feature-branches where this feature was developed, and afterwards merged into one of the main foodcoop-adam branches (`master` or `feature-group_order_ajax-adam`). The main branches probably contain additional changes to it (although I've tried to backport patches to the branches). When merging functionality upstream, please take these branches as a starting point only. Also, these branches were developed from one of the main branches in this fork, or from upstream.

The desire is to merge all of this into upstream, with configurable options when applicable.

To find out which commits are on master that aren't on other branches, make sure that you have all feature branches in your checkout of the repository, then run (see also [stackoverflow](http://stackoverflow.com/questions/1710894/using-git-show-all-commits-that-are-in-one-branch-but-not-the-others))

    for i in `git log --oneline --no-merges master | cut -d' ' -f 1`; do
      git branch --contains "$i" | grep -q -v '\smaster$' || git log -n1 --oneline $i;
    done

Please see [this document](https://docs.google.com/document/d/1RgnEOz-bds1fnwPOMhRbYHmwu62kZmQ2AJwppavBw8g/pub) (probably outdated by now) as well.