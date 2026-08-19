# Next.js dev server: manifests are read while they are zero bytes

Minimal reproduction for a race in the **dev server** between the bundler
rewriting its emitted manifests and the server reading them.

In dev, `RouteModule` loads its manifests with `shouldCache: !this.isDev`, so
**every request re-reads them from disk**. The bundler rewrites those same files
on every rebuild. A request that lands in the window between the file being
created and its contents being written reads a **zero-length** file.

Depending on which manifest loses the race, that surfaces as either:

```
⨯ Error: Manifest file is empty          # evalManifest, error code E328
⨯ SyntaxError: Unexpected end of JSON input   # loadManifest -> JSON.parse('')
```

and the affected request can return **HTTP 500**.

## Reproduce

```bash
npm install
npm run repro     # boots the dev server, then hammers it for 90s
```

The script keeps requests in flight continuously while touching a client
component to force rebuilds underneath them. It exits `0` and prints
`REPRODUCED` as soon as the error appears in `dev.log`.

Both ingredients matter: concurrent requests **and** a rebuild happening while
they are in flight. One request at a time will not reproduce this.

## Observed

Reproduced on `next@16.3.0`, webpack, macOS, Node 22 — typically within the
first 30s. Three manifests were seen losing the race:

| manifest | loader | symptom |
| --- | --- | --- |
| `.next/dev/server/app/<page>_client-reference-manifest.js` | `evalManifest` | `Manifest file is empty` (E328) |
| `.next/dev/server/next-font-manifest.json` | `loadManifest` | `Unexpected end of JSON input` |
| `.next/dev/build-manifest.json` | `loadManifest` | `Unexpected end of JSON input` |

In every observed case the file was **exactly zero bytes**, never partially
written garbage — and it stayed zero bytes for **more than 10ms**: instrumenting
the reader to re-read up to 5 times over ~10ms found the file still empty on
every attempt. So this is not a sub-millisecond torn write that a retry would
paper over; the manifest is genuinely absent-but-created for a sustained window.
