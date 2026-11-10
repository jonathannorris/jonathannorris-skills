# dt-pii-sanitize

Shared PII-filtering engine for CLI wrapper scripts. Intercepts CLI output and
strips personally identifiable information (names, emails, logins, avatars)
before it reaches the LLM context window.

## Usage

Each skill provides a thin wrapper (e.g. `gh-sanitize`) that
calls this engine with two arguments:

```bash
pii-sanitize <cli-command> [--strict] [cli-args...]
```

- `<cli-command>` — the CLI binary to invoke (e.g. `gh`)
- `--strict` — optional; blocks output entirely if residual PII is detected
- All remaining arguments are passed through to the CLI

## How It Works

1. Invokes the underlying CLI and captures output
2. Detects JSON vs plain-text output automatically
3. **JSON mode**: reads a sibling `pii-fields.json` from the calling wrapper's
   directory, builds a `jq walk()` filter, and recursively deletes PII fields.
   Falls back to regex if `jq` is unavailable.
4. **Plain text mode**: applies `sed`-based regex redaction for emails and
   git trailers (`Co-authored-by`, `Signed-off-by`, etc.)
5. **Spilled results** (opt-in, see below): rewrites result files the CLI wrote
   to disk, which never pass through stdout
6. **Strict mode**: fails with an error if any email patterns survive filtering

## Spilled Results (opt-in)

Some CLIs return a large result by writing the rows to a file and printing only
a manifest that names it. Filtering stdout then filters the manifest and leaves
the rows unfiltered on disk, where the next command reads them back raw.

Set `PII_SANITIZE_SPILL=1` (the wrapper's job) and the engine walks the CLI's
result manifest for files it wrote, then rewrites each one in place —
atomically, preserving the file's permissions, resolving symlinks so the file
that holds the rows is the file that gets rewritten — before stdout is printed.
This runs on a failed CLI run too: a CLI that spilled and then exited non-zero
left the same rows on disk.

| Format | Treatment |
|---|---|
| `jsonl` / `ndjson` | per line: structural field stripping + regex pass |
| `json` | whole-document structural field stripping + regex pass |
| `csv` / `tsv` | regex pass only — **not** structural, columns are not dropped |
| `parquet` and other binaries | **cannot be sanitized**; loud warning, and the run is blocked |

A sidecar `<name>.manifest.json` next to a result file is sanitized as JSON,
because it repeats the same column statistics.

Because this pass WRITES, discovery is deliberately narrow:

- only the envelope's own `result` descriptor is searched, never the result rows
  (`records`, `data`, `items`, …) — a path that arrives as query data is chosen
  by the queried system, not by the CLI
- a file is only rewritten when the object naming it also carries a manifest key
  (`rows`, `bytes`, `format`, `spilled`, `kind`, `records`), so an unrelated path
  elsewhere in the envelope is never touched
- **every path must sit inside the allowed spill locations**:
  `PII_SANITIZE_SPILL_ALLOW` (the wrapper's job — the CLI's results cache) plus
  the explicit destination named by a flag in `PII_SANITIZE_SPILL_TARGET_FLAGS`
  (`--spill-to <file>` or `--spill-to=<file>`) in this invocation. A manifest
  key beside a config file's path is not permission to rewrite the config file:
  a declared path outside the fence is reported and blocks the run, and a path
  outside it that was only guessed at is simply not the result file. Unset
  means nowhere, so a wrapper that enables the pass must set it
- the undeclared-key fallback (the CLI naming its file under a key this engine
  has not seen) only takes strings that end in a spill extension (`jsonl`,
  `ndjson`, `json`, `csv`, `tsv`, or a binary container, which is then refused
  loudly), and only from a descriptor whose `kind` does not say the rows stayed
  off disk (`summary`, `records`)

Nothing fails open. A file that cannot be read, cannot be rewritten, or has a
format the engine cannot handle is reported on stderr and left alone, and a
descriptor that declares rows on disk (`spilled: true`, `kind: result-file`)
whose file the engine cannot locate is reported the same way — "I found no spill
file" and "the CLI says there is one and I cannot see it" must not look alike.
In every one of those cases the engine blocks its own output rather than
printing a manifest that names a file it did not sanitize.

Unreadable output is one of those cases. The envelope is read with a leading
banner tolerated, because a CLI may print a deprecation or version line ahead of
its JSON and that text alone would sink a plain parse while the envelope behind
it still names a file. Output with a `{` or `[` **at the start of a line** that
yields no value at all is an envelope this engine cannot read (truncated,
corrupted), so it is treated as unverified and blocked. Brackets in the middle
of a line are prose — a CLI's usage text says `dtctl [command]` and
`dtctl query [flags]` — and prose is not an envelope: nothing was named, nothing
is blocked. A help invocation (`-h`, `--help`, `help`) skips the pass outright,
because no command ran that could have spilled.

Known gap, not addressed here: the same leading banner also stops the stdout
JSON key filter, which still gates on the raw output starting with `{` or `[`.
That path predates this pass and is left alone deliberately; widening it changes
the bytes printed for every wrapped command, not just for spilled runs.

The pass is off by default. A wrapper for a CLI that does not spill (`gh`)
leaves it off and behaves exactly as before. Once a wrapper does set
`PII_SANITIZE_SPILL`, the value is parsed (`1/true/yes/on` enable,
`0/false/no/off` disable, anything else enables and says so) — a value meant to
turn the protection on must never turn it off — and any value that leaves the
pass disabled is announced on stderr.

## Sweeping an existing cache

The pass covers runs made through the wrapper from now on. Result files a
direct CLI call or an older wrapper left behind are still raw:

```bash
pii-sanitize <cli-command> --sweep-spill
```

runs nothing and rewrites every file with a spill extension under the allowed
locations the same way a fresh spill is rewritten, then reports the count and
names every file it could not handle (a binary container stays raw and makes
the exit code non-zero). `dtctl-sanitize --sweep` is the wrapper's spelling.

## Configuration

Each skill ships its own `pii-fields.json` next to its wrapper script:
- `object_keys` — JSON keys whose entire value is deleted (e.g. `author`)
- `key_patterns` — regex patterns matched against all key names (e.g. `email`)
- `value_patterns` — regex patterns matched against VALUES regardless of their
  key, for identities that appear under a generic key (a top-K statistic in a
  result manifest is `{"v": "<account id>", "n": 84}` — the key is `v`). Each
  entry is a bare regex string or `{"pattern": ..., "replacement": ...}`.
  `--strict` checks these too: a residual value of a declared shape blocks the
  output the same way a residual email does.

Environment set by the wrapper: `PII_FIELDS_FILE`, `PII_SANITIZE_SPILL`,
`PII_SANITIZE_SPILL_ALLOW`, `PII_SANITIZE_SPILL_TARGET_FLAGS`; by the caller:
`PII_SANITIZE_STRICT`. See the engine's docstring for each.

## Contents

- [`pii-sanitize`](pii-sanitize) — shared PII filtering engine (Python, all platforms)
