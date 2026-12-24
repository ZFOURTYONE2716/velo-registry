# velo-registry

The list of published Velocodex packages, so a dependency does not need the
full `github:owner/repo@ref` spec:

```
velocodex add http
```

`registry.toml` maps an alias to a GitHub repository. Add an entry there to
publish a package.
