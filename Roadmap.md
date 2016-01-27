# Roadmap

This roadmap defines the things that we definitely want to have in the language and plan to do. It can grow over time, but it can only shrink once we do the tasks.

## Language

Stuff that has to do with the language syntax, semantic and runtime.

### Concurrency support

- [ ] [Define how to do channel select](https://github.com/manastech/crystal/issues/688)
- [ ] Fix/check `IO.select`
- [x] Fix/check `Process.run` (waitpid must not block)
- [ ] Run fibers on multiple threads, with a single IO loop and job stealing
- [ ] Add concurrency primitives like `WorkGroup`
- [x] Implement context switch in assembly
  - [x] For 32 bits
  - [x] For 64 bits

### Handle stack overflows

- [ ] Stack overflows should be detected and shown (https://github.com/manastech/crystal/issues/271)

### Process execution

- [x] Decide how to execute external processes (`Process.run`). There are already [three](https://github.com/manastech/crystal/pull/984) [different](https://github.com/manastech/crystal/pull/382) [pull requests](https://github.com/manastech/crystal/pull/379) about this.

## Platform

Stuff that has to do with where and how Crystal runs.

### 32-bits support

- [x] [Fix wrong assumptions about C types](https://github.com/manastech/crystal/issues/823)
- [x] Fix broken specs (BigInt, etc.)
- [x] Add to [omnibus](https://github.com/manastech/omnibus-crystal)
- [x] Add Vagrant config
- [x] Find out a way to automatically run specs for 32 bits (travis doesn't support it)

## Tools

Built-in tools integrated to the `crystal` command.

### [Package manager](https://github.com/manastech/crystal/issues/1357)

Crystal will provide a built-in package manager. We really want this to be the **only** package manager so it's easier to build a collaborative community.

We want a truly decentralized package manager. These ideas could make it work:

- No global directory where all deps are installed: it's local to each project (lib/libs directory)
- Each repo has a special branch (maybe `_releases`) with metadata for dependencies for each version. These are cummulative, so version 0.2 contains metadata for 0.1 and 0.2.
- Crystal provides a command to release a new version, pushing to that special branch, and creating a tag
- Use [Semantic Versioning](http://semver.org/) 
- Automatically download recursive dependencies
- Resolve conflicts
- Remove `Projecfile`, use YAML, both for `project.yml` and for the metadata file
- Include name and version in `project.yml`
- The name above is used for the directory in which it is installed, and used by `require "..."`, so for example "webmock.cr" will be installed in "lib/webmock", and that directory will contain the direct checkout of the project (so it has the `src` directory in it)
- The `require` logic changes to that if you do `require "foo"`, we check if there's `foo.cr` in CRYSTAL_PATH, or `foo/foo.cr`, or `foo/src/foo.cr` (this last one is the one that will be used for dependencies installed via the package manager). With this logic, the current CRYSTAL_PATH value doesn't need to change
- Probably [rename "libs" to "lib"](https://github.com/manastech/crystal/issues/321)

With the above, when you do `crystal deps install`, all first-level dependencies are gathered. From there we go to each depednency's repository and check out the special `_releases` branch to get all metadata for all versions of that first-level dependency. We apply this recursively until we get all the metadata for all involved libraries. The previous process should be fast, because only that metadata branch must be checked out, and only once for each library (and we can parallelize the requests). Then we can solve conflicts and install what's needed.

For discoverability, we can list github/bitbucket repositories that have crystal code and that also have that special `_releases` branch, which in turn contains all the information for every version of the library.

For all of this, the easiest thing would be to build on top of @ysbaddaden's [shards](https://github.com/ysbaddaden/shards), which already has the desired YAML format, probably has some logic for semver, etc.

### Automatic build/run

It would be awesome if you could download a project and just do `crystal build` or `crystal run` without arguments, and that builds/runs the default executable.

For this, we can use the name of the project (specified in `project.yml`) and use `./src/{{name}}/{{name}}.cr`.

This argless version also executes `crystal deps`, so that doing `crystal build/run` works out of the box (given you have the necessary dependencies).

### Docs generator

- [x] Improve the docs viewer
  - [x] Nicer style
  - [x] Allow searching types
  - [x] Allow searching methods
  - [x] Show inherited methods from superclasses and included modules
  - [x] Don't use HTML frames because they are [deprecated/discouraged](https://html.spec.whatwg.org/multipage/obsolete.html) (optional) 
- [ ] Support inter-linking between docs (we can start with http://www.docrystal.org/)
- [ ] Allow specifying a different README for the docs (so that we can, for example, have a better intro for the standard library)

### Debugger

This section needs to be defined.

## Standard library

Stuff provided by the standard library. If you wish to tackle some of these, please let us know! But first open an issue so we can discuss the best way to do it (and we'll link the issue in this page.)

Some types listed here might already exist but have incomplete functionality, or must be reviewed (we might need to mark this in the code somehow, similar to how, for example, Rust does it.)

- [x] zlib (integrate [@datanoise's](https://github.com/datanoise/zlib.cr), eventually)
- [ ] openssl (integrate [@datanoise's](https://github.com/datanoise/openssl.cr), eventually)
- [ ] File
- [ ] FileUtils
- [x] IO timeout
- [ ] Encoding support
- [x] HTTP::Client streaming
- [x] HTTP::Server streaming
- [ ] WebSocket
- [ ] Time
- [ ] TimeSpan
- [ ] TimeWithZone
- [ ] TimeZone
- [ ] Logger
- [ ] FTP
- [ ] SMTP
- [ ] DB interface
- [ ] Random interface
- [ ] SecureRandom
- [x] JSON
- [ ] XML