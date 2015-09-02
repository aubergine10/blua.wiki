Blua libraries adhere to the following style guides:

* [Semantic Versioning](http://semver.org/)
* [Ovine Labs Style Guide](https://github.com/Olivine-Labs/lua-style-guide) - with the following exceptions:
 1. in order to emphasise short-circuiting logic in functions, `locals` are _sometimes_ not defined at the top of the scope
 2. `camelCase` is used instead of `snake_case`, class names use `PascalCase`
 3. `rockspecs` are in a top-level subfolder, rather than the top-level folder
