## llpkg Directory Structure

```
+ {LibraryName}
   |
   +-- {Version}
        |
        +-- {NormalGoPkgFiles}
        |
        +-- .llpkg
              |
              +-- {InstallScriptForLibrary}
              |
              +-- {BuildScriptForGoPkgFiles}
```

## llpkg Version Management

llpkg in `go.mod`:

```
require (
    {LibraryName}@{Version}
)
```

For example

```
require (
    sqlite@3.48.0
)
```
