# node-mp3stream-openapi-spec

The OpenAPI 3.1 specification of the node-mp3stream API: the contract
between node-mp3stream (the server) and JSMusicDB (the client).

The whole specification is in [openapi.yaml](openapi.yaml). It is at
version **8.10.0**.

## What it covers

| Tag            | What it is for                                                     |
| -------------- | ------------------------------------------------------------------ |
| Authentication | Logging in, Bearer JWTs and refresh tokens                         |
| Media          | Temporary, capability-based media URLs for audio, Cast and DLNA    |
| Library        | Library scans and their progress                                   |
| Artwork        | Artwork caching and the image, JSON and XML proxy                  |
| Events         | The Server-Sent Events stream                                      |
| Playback       | Cast devices, DLNA renderers (8.0.0) and JSMusicDB windows (8.2.0) |
| Plugins        | Installing, managing and serving JSMusicDB plugins (new in 6.1.0)  |
| Uploads        | Uploading files to the collection, and naming them (new in 6.2.0)  |
| System         | The server's version                                               |

The `info.description` in the specification explains the rules that apply
across endpoints: how authentication works, why tokens never go in a URL,
how media and remote playback are delivered, how plugins are stored and
served, and how uploads work.

## Checking the specification

The specification is linted with [Redocly CLI](https://redocly.com/docs/cli/)
using its recommended rules. You need Node.js
and [pnpm](https://pnpm.io/).

```sh
pnpm install
pnpm run lint
```

`pnpm test` runs the same check. GitHub Actions runs it on every push and
pull request.

Warnings that are intended are listed, with the reason, in
[.redocly.lint-ignore.yaml](.redocly.lint-ignore.yaml). Add to that file
only when a warning cannot be fixed in the specification itself.

## Versioning

The specification follows semantic versioning:

- **Major:** a change that breaks existing clients or servers.
- **Minor:** something new and optional, such as an endpoint, an event or a
  plugin extension point. Existing clients and servers keep working.
- **Patch:** corrections to descriptions and examples.

Keep `info.version` in [openapi.yaml](openapi.yaml) and `version` in
[package.json](package.json) the same.

## License

[MIT](LICENSE)
