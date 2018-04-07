### Goals

* Ultimately to migrate all `myitcv.io/...` packages to a mono-repo, housed at https://github.com/myitcv/x
* Have multiple modules within the mono-repo, `myitcv.io/react` being one of them
* Drop any existing `_vendor` directories that were previously used to "cache" (dev) dependencies, e.g. [`myitcv.io/react/_vendor`](https://github.com/myitcv/react/tree/7cf02ba84fd89b1a37f7cb92e52600de6dc62b0f/_vendor)
* categorise issues/PRs in much the same way as the [Go project does](https://github.com/golang/go/wiki/HandlingIssues), e.g. `myitcv.io/react` issues would be prefixed by `react`, `react/cmd/reactGen` etc

### Notes

* The `go-import` meta tag for all `myitcv.io/...` packages needs to be the root of all packages, `myitcv.io` in this case:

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