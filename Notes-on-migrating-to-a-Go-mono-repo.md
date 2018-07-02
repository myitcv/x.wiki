_Ultimately this wiki will become a blog post, but maintaining here for now until things settle._

### Goals

1. Ultimately to migrate all `myitcv.io/...` packages to a mono-repo, housed at https://github.com/myitcv/x
2. This mono-repo should support `vgo` and, critically, be backwards compatible with "old" `go get`
3. https://godoc.org/ should work as expected
4. Have multiple modules within the mono-repo, `myitcv.io/react` being one of them. This will mean that we have submodules within the outer `myitcv.io` module (although it's not strictly required to have a root module, I will use it as a catch-all for any packages below `myitcv.io/` that are _not_ submodules)
5. Drop any existing `_vendor` directories that were previously used to "cache" (dev) dependencies, e.g. [`myitcv.io/react/_vendor`](https://github.com/myitcv/react/tree/7cf02ba84fd89b1a37f7cb92e52600de6dc62b0f/_vendor)
6. categorise issues/PRs in much the same way as the [Go project does](https://github.com/golang/go/wiki/HandlingIssues), e.g. `myitcv.io/react` issues would be prefixed by `react`, `react/cmd/reactGen` etc

### Pros

* Less overhead in terms of maintaining multiple repos, issue lists, CI setups etc
* ...

### Cons

* It's a change from where we are today; loss of continuity, history etc (although the history of the old repos will remain intact in the original repo)
* ...

### Notes

* The custom import paths for all `myitcv.io/...` packages will continue to be driven by https://myitcv.io, which is an extremely basic (and hacky) Google App Engine Go App (source code https://github.com/myitcv/myitcv.io). Once everything is migrated to the mono-repo we can remove the explicit package listing and tidy things up considerably
* The `go-import` `git` meta tag for all `myitcv.io/...` packages needs to be the root of all packages, `myitcv.io` in this case:

```bash
$ curl https://myitcv.io/gogenerate?go-get=1

<!DOCTYPE html>
<html>
<head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
        <meta name="go-import" content="myitcv.io git https://github.com/myitcv/x">
        <meta name="go-source" content="myitcv.io https://github.com/myitcv/x/wiki https://github.com/myitcv/x/tree/master{/dir} https://github.com/myitcv/x/blob/master{/dir}/{file}#L{line}">
        <meta http-equiv="refresh" content="0; url=https://godoc.org/myitcv.io/gogenerate">
</head>
<body>
Redirecting to docs at <a href="https://godoc.org/myitcv.io/gogenerate">godoc.org/myitcv.io/gogenerate</a>...
</body>
</html>
```

* `vgo` works without needing to publish modules (see "Publishing" section https://research.swtch.com/vgo-module). ~However, per https://github.com/golang/go/issues/24687#issuecomment-379056477 there appear to be some issues within submodules when resolved from VCS for custom import paths.~ I am also publishing pre-release modules using https://github.com/myitcv/pubx. The `go-import` `mod` meta tag is then used to refer to these published packages:

```bash
$ curl https://myitcv.io/blah2?go-get=1

<!DOCTYPE html>
<html>
<head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
        <meta name="go-import" content="myitcv.io git https://github.com/myitcv/x">
        <meta name="go-import" content="myitcv.io/blah2 mod https://raw.githubusercontent.com/myitcv/pubx/master">
        <meta name="go-source" content="myitcv.io https://github.com/myitcv/x/wiki https://github.com/myitcv/x/tree/master{/dir} https://github.com/myitcv/x/blob/master{/dir}/{file}#L{line}">
        <meta http-equiv="refresh" content="0; url=https://godoc.org/myitcv.io/blah2">
</head>
<body>
Redirecting to docs at <a href="https://godoc.org/myitcv.io/blah2">godoc.org/myitcv.io/blah2</a>...
</body>
</html>
```

* ~It appears however that the old `go get` does not like there being two `go-import` meta tags which satisfy a `myitcv.io/...` package. Raised as https://github.com/golang/go/issues/24751~
* ~The issue with the dual-meta tags also affects https://godoc.org/, because it (https://godoc.org/) uses `go get` in order to access code. Otherwise, however, things appear to work well: https://godoc.org/myitcv.io/blah. This has been raised as https://github.com/golang/gddo/issues/558~
* It seems my approach to migrating package-by-package is [somewhat flawed](https://github.com/golang/go/issues/24788). The "issue" is me creating a mono-repo that has as its effective import path `myitcv.io`. Because unless I move everything over in one go, then `vgo` or `go` both have to handle a situation where there is one repo that is rooted at `myitcv.io` and others that are rooted one level deeper. And `vgo|go` understandably can't handle that
  * This actually has the consequence that a package in the mono-repo that depends on another package in the mono-repo has to do so via a `replace` directive until the "flip" is complete. [e.g. `immutable`](https://github.com/myitcv/x/blob/96ff0d4330f2662fcdb17aa2f9318cbabf06b35e/immutable/go.mod#L10-L12)
  * Also, once the "flip" is complete I will need to drop the exceptions from [this `.gitignore`](https://github.com/myitcv/cachex/blob/master/.gitignore), thereby ignoring everything `myitcv.io/...` 
* `vgo test ./...` at the root modifies the root `go.mod`; related to https://github.com/golang/go/issues/26048
* `vgo install pkg` installs to `GOBIN` using the module version suffix; https://github.com/golang/go/issues/24667

### CI

* Much like the original motivation for committing [`_vendor` to my repos](https://github.com/myitcv/react/tree/7cf02ba84fd89b1a37f7cb92e52600de6dc62b0f/_vendor), I want my CI to behave in a deterministic way. But I don't want to have to commit all those dependencies to my mono-repo (which would massively burden users of my code). Hence I am maintaining https://github.com/myitcv/cachex. The CI then uses https://github.com/myitcv/cachex augmented with https://github.com/myitcv/pubx for `myitcv.io/...` packages [as its `GOPROXY`](https://github.com/myitcv/x/blob/f591dcc2d6822ecafa384190ef45f5c333f4f82d/_scripts/run_tests.sh#L9-L39). This means if a dependency is missing from `cachex` or `pubx` then the CI build will fail. It is worth noting that that both https://github.com/myitcv/cachex and https://github.com/myitcv/pubx are in effect append-only repositories (although I don't currently have anything that enforces this - see TODO)
* To simplify the process of publishing modules I have developed [`myitcv.io/cmd/modpub`](https://github.com/myitcv/x/tree/master/cmd/modpub). This takes a clone of a `git` repo and a target directory and "publishes" modules within the `git` repo into the target directory. This target directory is then pushed to Github as https://github.com/myitcv/pubx, per above
* Much like others, I needed to use a Personal Access Token to avoid Github rate limits. For more details see the [Github help article](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) (no scopes required) and the appropriate [line in my test runner](https://github.com/myitcv/x/blob/f591dcc2d6822ecafa384190ef45f5c333f4f82d/_scripts/run_tests.sh#L17)

### Issues/`vgo` enhancements/proposals

All issues listed above have been [raised in the Go repo](https://github.com/golang/go/issues?utf8=%E2%9C%93&q=is%3Aissue+author%3Amyitcv+milestone%3Avgo+)

In addition, I link here to a number of interesting issues/proposals:

* ~Proposal: cmd/go: allow "go run" without arguments - https://github.com/golang/go/issues/22726~
  * ~Would work particularly well with `vgo`~
  * ~And would be particularly useful in `go:generate` directives~
  * Effectively parking because of https://github.com/golang/go/issues/25416 - i.e. `go run pkg` will never be as fast as running a `go install`-ed program. Hence we will write `gr` to wrap `go list -export` to determine whether we need to build a new program binary, then cache it and use the cache entry ID as effectively the cache key
  * Also raised https://github.com/golang/go/issues/25922 to discuss the question of tooling, which happens to be very related
* Not required, but useful, the ability to list all available versions of a module https://github.com/golang/go/issues/25656
* x/vgo: integrate with guru, goimports, etc - https://github.com/golang/go/issues/24661
  * Would allow vetters/linters/tools that require type information to access that from the build cache
  * Therefore applies to `gocode` et al. Per @rsc, for Go 1.10 it suffices to use `vgo install` of the packages
  * Per [this golang-dev thread](https://groups.google.com/d/msg/golang-dev/UUdtVkq0J_s/FdisiNluCwAJ), `vet` already has these powers. Other tools need these powers in a `vgo` world
  * An initial cut of this a solution has been created as [`myitcv.io/vgoimporter`](https://github.com/myitcv/vgoimporter)
  * Until a `go/types`-dependent tool is converted to be `vgo`-aware however it will fail. e.g. `stringer`. More specifically, `go/importer` (which is typically used by `go/types`-dependent tools) is not `vgo`-aware, and hence when it tries to resolve an import via the old `$GOPATH/pkg` route it will fail because `vgo` uses the build cache. And this is what [`myitcv.io/vgoimporter`](https://godoc.org/myitcv.io/vgoimporter#New) does; uses the relevant build files for import-resolution.
  * The ultimate solution here from an importer perspective is being discussed here https://github.com/golang/go/issues/14120#issuecomment-383994980
* Getting module import information from `vgo list -json` - https://github.com/golang/go/issues/24042
  * Just generally useful
* Use of `internal` packages/modules: https://github.com/golang/go/issues/25164

### Open questions

* Do we need to have a `go.mod` file at the repo root? i.e. https://github.com/myitcv/x/blob/master/go.mod

### TODO

* Enforce https://github.com/myitcv/cachex and https://github.com/myitcv/pubx being append-only repositories