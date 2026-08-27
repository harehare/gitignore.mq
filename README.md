<h1 align="center">gitignore.mq</h1>

A [`.gitignore`](https://git-scm.com/docs/gitignore) pattern parser and matcher implemented as an [mq](https://github.com/harehare/mq) module.

## Features

- `*`, `?`, and `[...]` (with `[!...]`/`[^...]` negation and ranges like `[a-z]`)
- `**` — `a/**/b` (zero or more directories), `**/foo` (any depth), `foo/**` (everything inside)
- Leading `/` or any inner `/` anchors the pattern to the root; no slash (aside from a trailing one) matches at any depth
- Trailing `/` restricts the pattern to a directory and everything inside it
- `!` negation to re-include a previously matched path (later patterns win)
- Blank lines and `#` comments are skipped; `\#` and `\!` escape a literal leading `#`/`!`
- `\` escapes the following character anywhere in a pattern

## Installation

Copy `gitignore.mq` to your mq module directory, or place it anywhere and reference it with `-L`.

```sh
cp gitignore.mq ~/.local/mq/config/
```

### HTTP Import

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/gitignore.mq" | gitignore::gitignore_is_ignored(read_file(".gitignore"), "node_modules/pkg/index.js")' -I null
```

## API

| Function | Description |
|---|---|
| `gitignore_parse(input)` | Parses `.gitignore` contents into an array of pattern entries |
| `gitignore_match(patterns, path)` | Tests `path` against parsed patterns, returns `true` if ignored |
| `gitignore_is_ignored(text, path)` | Parses `text` and tests `path` in one call |

Each pattern entry is a dict: `{"pattern": <original line>, "regex": <compiled regex>, "negate": <bool>, "dir_only": <bool>}`.

`path` is matched as given — a leading `/` is stripped, but callers are expected to pass a path relative to the `.gitignore`'s location using `/` separators.

## Example

Given `.gitignore`:

```gitignore
# dependencies
node_modules/

# build output
dist/
build/**

# logs
*.log
!important.log

/config.local.toml
```

```sh
# Parse once, then test many paths
mq -I raw 'import "gitignore" | gitignore::gitignore_parse(.)' -F json .gitignore

# Test a single path
mq -I raw 'import "gitignore" | gitignore::gitignore_is_ignored(., "node_modules/pkg/index.js")' .gitignore
# => true

mq -I raw 'import "gitignore" | gitignore::gitignore_is_ignored(., "important.log")' .gitignore
# => false

# Filter a list of candidate paths down to the ones that are NOT ignored
mq -I raw 'import "gitignore" | let patterns = gitignore::gitignore_parse(.) | filter(["src/main.rs", "dist/bundle.js", "important.log"], fn(p): !gitignore::gitignore_match(patterns, p);)' .gitignore
# => ["src/main.rs", "important.log"]
```

## Compatibility

Requires [mq](https://github.com/harehare/mq) v0.6 or later.

## License

MIT
