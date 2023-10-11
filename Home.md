Welcome to the geocoder wiki!

This is a fork of [alexreisner/geocoder](https://github.com/alexreisner/geocoder) which has been customised to utilise the provider [getAddress()](https://getaddress.io/).

Going forward the plan is to move these customisations from the master branch to a get-address-x.y.z-{jira-ticket-number} branch. That branch will be a customisation of version x.y.z of geocoder.

Currently the latest geocoder is v1.8.1, if v1.8.2 is released it is expected that steps similar to the following will be used to reapply these customisations to the latest geocoder version.

```
git clone git@github.com:salesmaster/geocoder.git
cd geocoder
git remote add upstream https://github.com/alexreisner/geocoder.git
git fetch --all
git checkout get_address_1.8.1-sm950
git checkout -b get_address_1.8.2-smXXX
git rebase v1.8.2
git push --set-upstream origin get_address_1.8.2-smXXX
```

If you have already got a local repo that needs updating to know about a new release made upstream

```
git merge upstream/master
git fetch upstream --tags
git checkout get_address_1.8.1-sm950
git checkout -b get_address_1.8.2-smXXX
git rebase v1.8.2
git push --set-upstream origin get_address_1.8.2-smXXX
```