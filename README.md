# cajum

I wrote cajum after the third time pin fix in Dockerfiles broke a release; it is one Python file.

cajum - pin fix for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/cajum/releases) and [wiki](https://github.com/gomyx/cajum/wiki)

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m cajum sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/cajum
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
cajum [note] instruction #1: the latest tag is mutable and breaks reproducible builds
cajum [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
cajum [pass] instruction #3: build arguments declared before FROM are only visible to FRO
cajum [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
cajum [repair] instruction #5: a .dockerignore file controls what reaches the build context
cajum [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
cajum [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cajum only handles pin fix for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
