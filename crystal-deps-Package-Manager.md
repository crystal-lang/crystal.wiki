The command

`crystal deps (install|upgrade)`

can be used to manage dependencies for your project.  The command depends on a `Projectfile` defined in the root of your project directory tree.  A sample `Projectfile` for a web app might look like

```
deps do
  github "manastech/frank", "mtfrank"
  github "manastech/crystal_redis"
end
```

This will instruct `crystal deps install` to clone the github repo "manastech/crystal" to `libs/mtfrank` and "manastech/crystal_redis" to `libs/redis`.  `crystal deps` actively removes crystal[-\_] prefixes and [-\_]crystal suffixes.

You would then be able to require these libs in your project like:

```
require "mtfrank/frank"
require "redis"
```

Path dependencies are also valid.  For example:

`  path "~/working/crystal-oauth"`