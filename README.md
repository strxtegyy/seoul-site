# Seoul — site + update manifest

This repo serves two things from one place:

- `index.html` — the download page people visit
- `update.json` — the manifest the client reads on launch

They stay in sync because the page renders itself from the manifest. Update `update.json` and
the page updates too.

## Turning on Pages

1. Push these files to a repo. Either a `gh-pages` branch, or `main` with a `/docs` folder — if
   you use `/docs`, put all of this inside it.
2. Repo **Settings → Pages → Build and deployment**. Source: *Deploy from a branch*. Pick the
   branch and folder from step 1.
3. Wait for the first deploy, then confirm both URLs load:
   - `https://<user>.github.io/<repo>/`
   - `https://<user>.github.io/<repo>/update.json`
4. Put that second URL into `MANIFEST_URL` in `UpdateManager.java`, rebuild the client.

The manifest URL must be HTTPS. GitHub Pages is HTTPS by default, so this is only a problem if
you move to your own host later.

## Publishing a release

1. Bump `mod_version` in `gradle.properties`.
2. `gradlew clean build`
3. Take `build/libs/seoul-<version>.jar` — **not** the `-slim` one. Slim is the plain Loom
   output and is missing bundled dependencies.
4. Create a GitHub release, attach that jar, and copy the asset's download URL.
5. Hash it:
   - `sha256sum seoul-<version>.jar`
   - Windows: `certutil -hashfile seoul-<version>.jar SHA256`
6. Edit `update.json` with the new version, url and sha256. Commit.

Upload the jar **before** committing the manifest. In the gap between the two, clients read a
version whose download doesn't exist yet and report a failed update.

## update.json

```json
{
  "version": "1.5.7",
  "minecraft": "26.1.2",
  "url": "https://github.com/<user>/<repo>/releases/download/v1.5.7/seoul-1.5.7.jar",
  "sha256": "<64 hex characters>"
}
```

`version` is compared against the client's own version as an exact string — it has to match
`mod_version` character for character. `minecraft` is only used by this page; the client
ignores it.

## Checking it works

Set `version` to something fake and high, like `9.9.9`, with a deliberately wrong `sha256`.
Launch a real (non-dev) install. The client should download, reject the hash, log
`Update hash mismatch`, and install nothing. Put the real values back afterwards.
