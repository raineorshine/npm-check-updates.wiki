[salita](https://github.com/tbranyen/salita) is another tool to update your package.json versions. Here are the differences I have gleaned. I've left out features they both have, as well as features whose only difference is opt-in/opt-out. This is accurate as of February 17, 2015 and will likely change.

## npm-check-updates (2.0.0-alpha.7)
- unit tests
- preserves versioning format given in package.json (e.g. 1.x -> 2.x)
- looks into descendant directories for the closest package.json
- can filter by package name via string or regex
- can target dependencies, devDependencies, or both.
- can optionally update to unstable versions
- can check global packages

## salita (0.7.0)
- elegant, colored output
- can specifically ignore updates to packages that are pegged to a single version, rather than a range
- json output
- can return an exit code equal to the number of packages that need updating