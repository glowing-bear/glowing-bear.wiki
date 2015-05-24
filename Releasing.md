# Summary
We have two principal branches:
* The `master` branch, that contains the latest version of the project.
* The `gh-pages` branch is the commit that is hosted on [https://glowing-bear.github.io/glowing-bear](https://glowing-bear.github.io/glowing-bear) and is considered stable.

Once in a while we want to do a release of the project by deploying master on gh-pages

# Actions
## Before releasing
* If the release contains new features we should announce our intention of releasing on #glowing-bear to give potential testers enough time to test
* We should make sure that the automatic tests are passing
* Some [manual testing](https://github.com/glowing-bear/glowing-bear/wiki/Manual-testing-checklist) should be done as well

## When releasing
* Bump versions in `manifest.json`, `package.json` and `manifest.webapp`
* Commit the changes
* Tag the commit
* Merge `master` in `gh-pages`
  * Make sure to resolve potential conflicts in the JavaScript includes from minification. This requires rebasing `use-minification` onto `master` (and force-pushing the result).
* Minify the JavaScript files with `npm run minify` and commit `min.js` and `min.map`
* Push to origin (and don't forget to push the tags as well)

## After releasing
* Write the release notes
* Bugs that are linked to a particular release should be treated in priority