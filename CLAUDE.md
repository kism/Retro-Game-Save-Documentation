# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Reverse-engineering notes on retro game save files: offsets, checksums, layouts. No code, build, lint or tests: it is Markdown docs plus binary reference files.

## Layout

`<platform>/<game>/` with lowercase slug names (`n64/`, `dreamcast/`, `3ds/`). Each game folder may contain:

- `README.md`: the documentation for that save format
- `bookmarks/*.hbk`: Hex Workshop bookmark files (binary; edit them in Hex Workshop, not by hand)
- `saves/`: the author's real save dumps used for diffing. The filenames carry meaning (e.g. `...eep.4b.MOVE.Groundpound` = progress step plus what changed), so never rename them.

The root `README.md` indexes games per platform and lists each platform's endianness and save types. When you add a game, add it there with a relative link.

## Doc conventions

- Offsets are hex without a `0x` prefix, written as ranges like `1F8 - 1F9`, usually in Markdown tables.
- Endianness is per platform: N64 is big endian, Dreamcast is little endian. State the value type (e.g. 32-bit unsigned) when it is known.
- Mark uncertain findings with `?` or "Unconfirmed" instead of stating them as fact.
- Link with relative paths. Absolute GitHub URLs went stale before (they pointed at `master`; the default branch is `main`).

## Analysing saves

Binary saves can be inspected with `xxd`, and two dumps compared with `cmp -l a b`. Diffing consecutive progress dumps in `saves/` is how most offsets were found.
