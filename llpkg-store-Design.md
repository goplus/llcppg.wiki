## llpkg Directory Structure

```
+ {LibraryName}
   |
   +-- {Version}
   |     |
   |     +-- {NormalGoPkgFiles}
   |     |
   |     +-- .llpkg (optional)
   |           |
   |           +-- {InstallScriptForLibrary}
   |           |
   |           +-- {BuildScriptForGoPkgFiles}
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

## llgo get

```
llgo get {LibraryName}[@{Version}]
```

