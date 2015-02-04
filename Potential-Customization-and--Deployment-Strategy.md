You may find yourself wanting to make small changes to the [Code for America Municipal project](https://github.com/codeforamerica/MuniciPal) before deploying (for instance, to change the [footer](https://github.com/codeforamerica/MuniciPal/blob/master/app/views/layouts/_footer.html.erb)).

This document describes one way to do that.

Initial setup:

1. Fork this project.
2. Create a new branch (e.g. `git checkout -b yourcity-customized`)
3. Make changes on the new branch
4. Deploy the new branch to heroku (e.g. `git push -f heroku yourcity-customized:master`)

You'll also want to get ready to sync with upstream (you'll use this later).

1. Add the upstream repo: `git remote add upstream git@github.com:codeforamerica/MuniciPal.git`
2. `git checkout -b upstream-master upstream/master`

Then every time you want to sync with upstream changes:

1. Get a local copy of new upstream changes: `git checkout upstream-master && git pull`
2. Merge those new changes to your master branch: `git checkout master && git merge upstream-master`
3. Reapply your customizations on top of the latest code from upstream-master: `git checkout yourcity-customized && git rebase master`
4. Redeploy to heroku (e.g. `git push -f heroku yourcity-customized:master`)