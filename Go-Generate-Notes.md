### Where does `go generate` fit into things? 

`go generate` is best explained in the [introductory blog article](https://blog.golang.org/generate), but here is a diagram that gives a visual overview of where `go generate` is used in the development process, along with the other `go` commands:

![](https://s3-eu-west-1.amazonaws.com/github.com-myitcv-g/images/go_generate_overview.png)

### Glossary

* **[`go generate`](https://blog.golang.org/generate)** - a Go command that helps facilitate the generation of Go code from Go code
* A file that contains a `go generate` directive is referred to as a **source file** in the generation process. A generator may need to analyse the package to which the source file belongs; this is referred to as the **source package** in the generation progress
* A **generator** - a Go program that is capable of being run as a `go generate` directive command (i.e. understands the [environment in which `go generate` directives are called](https://golang.org/cmd/go/#hdr-Generate_Go_files_by_processing_source))
* A generator is either a **typed generator** or an **untyped generator**. Typed generators require type checking of the source file or package; untyped generators do not require any form of type checking (typically relying on analysis of [syntax trees](https://godoc.org/go/ast) alone)


### Tip: Regenerate files as part of CI

Whilst all generated files should be committed to your version control system (VCS), you should also have something approximating the following sequence as part of your CI build:

* delete all generated files
* regenerate
* verify that your commit is "clean" (i.e. the state of the repository matches that of the commit; in git terms, `git status --porcelain` returns nothing) 

### Tip: Use a consistent naming strategy for generated files

Whether you are a human inspecting code, or a machine doing something with "all generated files", we need a way of quickly identifying generated files vs non-generated. Filenames are the most convenient means of so doing. Perhaps something like `gen_*`?

If some further identification is needed by filename, a suffix approach can be followed. For example the [Protocol Buffers](https://developers.google.com/protocol-buffers/) output files named `*.pb.go`. In an ideal world, following the suggestion of a `gen_*` prefix, they would instead of have output files called `gen_*.pb.go` - the prefix tells us the file is generated, the extension supplement tells us (by loose convention) that it's a `pb` (ProtoBuf) file.

Having a consistent naming strategy also makes it easier to identify files to ignore from checks like `go lint`

### Tip: Make sure your generators are idempotent

A non-idempotent generator will generally be caught by regenerating files as part of your CI (see above). The checklist generally involves:

* not including anything date/time related in the output
* when generating output based on unordered collection structures (like maps), iterate through a total ordering of, for example, the keys to ensure the output order is consistent

### Tip: Generate code from generated output

It is entirely legitimate to generate code that itself becomes a source for a further code generation iteration. Use something like [`gg`](https://github.com/myitcv/gg) to automate the chaining and iteration towards a fixed point