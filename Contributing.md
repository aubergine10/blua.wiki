## What to change

Here's some examples of things you might want to make a pull request for:

* New features
* Bugfixes
* Optimisations
* Lua 5.1 & 5.2 compatibility

If you have a more deeply-rooted problem with how a library is built or some of the stylistic decisions made in the code, it's best to create an issue before putting the effort into a pull request. The same goes for new features - it is best to check the project's direction, existing pull requests, and currently open and closed issues first.

## Code Style

Blua follows the [Olivine-Labs Style Guide](https://github.com/Olivine-Labs/lua-style-guide) -- with the following exceptions:
 1. in order to emphasise short-circuiting logic in functions, `locals` are _sometimes_ not defined at the top of the scope
 2. `camelCase` is used instead of `snake_case`, class names use `PascalCase`
 3. `rockspecs` are in a subfolder, rather than the top-level folder
 4. source files are in `blua` folder rather than `src` folder ([why?](http://kiki.to/blog/2014/04/12/rule-5-beware-of-multiple-files/))

In addition, we also follow the [6 rules of authoring Lua modules](http://kiki.to/blog/2014/03/30/a-guide-to-authoring-lua-modules/).

## Version Numbering

Blua libraries use [Semantic Versioning](http://semver.org/).

## Specifications

This project uses [busted](https://github.com/Olivine-Labs/busted) for its specs. If you want to run the specs, you will have to install it first. Then just execute the following command from the specs folder:

```
busted
```

## Using Git appropriately

1. [Fork the repository](https://help.github.com/articles/fork-a-repo/) to your Github account.
2. Create a topical branch - a branch whose name is succinct but explains what you're doing, such as "lua51-compat"
3. Make your changes, committing at logical breaks.
4. Push your branch to your personal account
5. [Create a pull request](https://help.github.com/articles/using-pull-requests)
6. Watch for comments or acceptance

Please make separate branches for unrelated changes!

## Licensing

Blua is MIT licensed. See details in the LICENSE file. This is a very permissive scheme, GPL-compatible but without many of the restrictions of GPL.