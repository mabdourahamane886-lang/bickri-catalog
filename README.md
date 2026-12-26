# Bickri package catalogue

This list gives the address of a [Bickri](https://github.com/mabdourahamane886-lang/bickri) package from its name.
The `bickri package` command reads it:

```sh
bickri package search words
bickri package add name
```

## Adding a package

1. Publish the package from its own public Git repository with `bickri package publish`.
2. Open a pull request here that adds it to `packages.json`:

```json
{
  "packages": {
    "chart": {
      "address": "https://github.com/someone/chart",
      "description": "Draws bars and lines",
      "keywords": ["graph", "svg"]
    }
  }
}
```

The name uses letters, digits and `_`, and must not be the name of a Bickri module. The address must start with
`https://`. New versions are read from the package's repository: nothing needs to be changed here afterwards.

## Safety

Being in this list is not a guarantee: a package runs with the same rights as the program that uses it. Install only
those you trust.
