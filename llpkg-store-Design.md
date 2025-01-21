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

Its workflow is as follows

```
list tags to get latest version if {Version} not specified
wgetIfNoCache https://github.com/goplus/llpkg/releases/download/{LibraryName}@{Version}/Package.zip // or: .../Package.tar.gz
unzip {CacheDir}/{LibraryName}@{Version}/Package.zip
...
```

