### Motivation

* Many vetters etc (including `gocode`) require type information. We could use [`go/loader`](https://godoc.org/golang.org/x/tools/go/loader) but this is slower compared to package assembly files... and it would mean every such tool needs to do this analysis (unless all tools are rewritten as libraries sharing the same analysis, also possible, basically what `honnef` is doing)
* ~~`go install` is all or nothing. That is to say, if there are any errors during the install of the effective package specification, there will not be any changes to `GOPATH` `lib/**/*` or `bin/**/*` directories~~
+ `go install` cannot directly be told to install test dependencies
+ `go/build.Import` does not compute stale
+ `go list` cannot be told to work recursively... i.e. you don't get the `-json` output from the `.Deps` of a package
+ `go list` `{{.Deps}}` does not include test dependencies...

### Overview

* Command line args are package spec
* Package spec is a spec of what to "watch"
* Package spec gets exploded into an effective package spec, i.e. `github.com/myitcv/...` gets exploded into the various packages that match that spec
* For now, "watching" means: for a package means and all its deps (including test dependencies), `go install` whenever the package or one of its dependencies changes
* The package spec may change over time (i.e. new package created that matches spec)

### What to watch

For a package spec need to watch:

* all directories containing packages matching spec (across all `GOPATH` values - this specifically catches the rare case of a package moving to a more specific path in `GOPATH` from a less specific one)

_Note the containing directory might itself be a package matching the spec; don't double count_

For a given package need to watch:

* package directory
* transitive dependencies directories (again, this includes test dependencies)

### Reacting to changes

Watchers will be created on directories. [Events](https://godoc.org/github.com/fsnotify/fsnotify#Op) will need to be handled for the following cases of watched directories:

_**TODO**: specify this in more detail_

* Event is on a directory containing a package being watched
* Event is on package directory being watched
* Event is on file/directory within directory being watched

### Not supported

* Doesn't try to take into account different mount points etc; the user (caller) needs to coordinate that
