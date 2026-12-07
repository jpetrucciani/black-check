# black-check

GitHub Action for [black](https://github.com/psf/black)

## Inputs

### `path`

**Optional** The path to run black on

**Default** `"."`

### `black_flags`

**Optional** Optional black flags (refer to `black --help`)

**Default** `""`

## Outputs

None

## Example usage

```yaml
uses: jpetrucciani/black-check@main

# or specify a path!
uses: jpetrucciani/black-check@main
with:
  path: '.'

# or specify more flags!
uses: jpetrucciani/black-check@main
with:
  black_flags: '--exclude ./env/'
```

> Note: `@master` is automatically kept in sync with `main` for backwards compatibility, or you can pin to a specific release tag (e.g. `@26.10.1`).
