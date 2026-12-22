# Plan: API spec 7.0.0 for format 2 and MusicBrainz lookups

Status: not started. Part of the move to format 2 described in scanner.py's
`fileformat-plan.md`. node-mp3stream 7.0.0 implements this spec.

## Why

scanner.py 3.0.0 writes the collection as `node-music.v2.json`, in a new
format, and looks up missing MusicBrainz IDs after each scan. The spec
describes the old file name and fields, and has no way to start a lookup or
to report one.

## Changes

### `info.description`

- Replace the "Library entries" section, which describes `start` and `end`
  on entries of `node-music.json`. New text: the collection is
  `/data/node-music.v2.json`, in format 2 as scanner.py's README describes
  it. A cue track has `start` and `end`, in seconds, and shares its `file`
  with other tracks. Link to the README instead of copying the format.
- Say that `/data/node-music.v2.json` and `/data/progress.txt` are sent with
  `Cache-Control: public, max-age=0`, and that `node-music.json` is no
  longer served.
- `info.version`: 7.0.0.

### `POST /lookup`

New, tag `Library`, operationId `startMusicBrainzLookup`, `BearerJwt`.

- Runs scanner.py with `--lookup-only`: it looks up MusicBrainz IDs for
  artists and albums that have none, and rewrites the collection.
- `202` when started or queued, `401`, `500`, as `POST /rescan`.
- Shares the scan queue: one scanner process at a time. A lookup asked for
  during a scan waits for it. A lookup asked for while the scan's own lookup
  pass runs, or with a lookup already waiting, isn't started again (still
  `202`).
- Progress through `/progress` and `library.scan-progress`, with status
  `looking-up`.

### `ScanProgress` and `LibraryScanEventData`

- `status` gets a fourth value: `looking-up`.
- `progress` is the percentage of the current phase. A rescan reports
  `scanning`, then `looking-up`, then `ready`; a lookup on its own only
  `looking-up`.
- Describe the values in the schema; today the enum has no description.
- The two are separate schemas today, with the same fields
  (`ScanProgress` near line 2645, `LibraryScanEventData` near line 3228).
  Make `LibraryScanEventData` a `$ref` to `ScanProgress`, so they can't
  drift.

### `POST /rescan` and `commitUpload`

- `/rescan`: a scan now ends with a MusicBrainz lookup, so it reports
  `scanning` and then `looking-up`. The library can be used as soon as the
  status is `looking-up`: the collection is written by then.
- `commitUpload`: same note for its scan of the changed folders.

### `PLUGINS-API-SPEC.md`

Nothing in it refers to the collection file. Check again once JSMusicDB's
plugin API adds track fields (`artists`, `mbid`).

## Release

Spec 7.0.0. Then update the `api-spec` submodule in node-mp3stream and in
JSMusicDB, and regenerate: `scripts/generate-openapi.mjs` in
node-mp3stream, `pnpm run spec:generate` in JSMusicDB.
