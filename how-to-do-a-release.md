* `npm version $TYPE -m "%s: brief description"` where TYPE is one of patch, minor, major (see `npm version -h`)
* `git push --tags`
* `gh release create $TAG` e.g. `gh release create v2.1.0`
  * Use "Write using generated notes as template" so you get the commit changelog link automatically
* `npm publish` (probably requires authenticating in browser / 2FA)