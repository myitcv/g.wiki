### Glossary

* *[`go generate`](https://blog.golang.org/generate)* - a Go command that helps facilitate the generation of Go code from Go code
* *A generator* - a Go program that is capable of being run as a `go generate` directive command (i.e. understands the [environment in which `go generate` directives are called](https://golang.org/cmd/go/#hdr-Generate_Go_files_by_processing_source))
* A generator is either a *typed generator* or an *untyped generator*. Typed generators require type checking of the source Go code; untyped generators do not require any form of type checking (typically relying on analysis of [syntax trees](https://godoc.org/go/ast) alone)

### Generated files and CI

Whilst all generated files should be committed to your version control system (VCS), you should also have something approximating the following sequence as part of your CI build:

* delete all generated files
* regenerate
* verify that your commit is "clean" (i.e. the state of the repository matches that of the commit; in git terms, `git status --porcelain` returns nothing) 

### Have a consistent naming strategy for generated files

Whether you are a human inspecting code, or a machine doing something with "all generated files", we need a way of quickly identifying generated files vs non-generated. Filenames are the most convenient means of so doing. Perhaps something like `gen_*`?

If some further identification is needed by filename, a suffix approach can be followed. Indeed I would like to have seen the [Protocol Buffers](https://developers.google.com/protocol-buffers/) team follow this approach, resulting in files called `gen_*.pb.go`

### Make sure your generated output is idempotent

For 