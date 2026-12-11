# How RayekDeckyStore works

Looking for the address or the plugins? They are in the [README](../README.md).

There is no server. `plugins.json` is the entire store: Decky fetches it, parses it as a list
of plugins, and downloads each zip straight from its own GitHub release.

`build_store.py` regenerates the file. It reads `plugin.json` from each plugin repo on GitHub for the
name, author, description and tags, lists published stable releases, and hashes each new
published zip so Decky can verify what it downloaded. Every version already in the store stays: if one disappears
from GitHub, the script stops and leaves `plugins.json` as it is (to retire a version, delete it from
`plugins.json` by hand). Store artwork is kept in `assets/` and plugin IDs stay stable. Draft and prerelease versions are excluded. **The address never changes.**

```bash
python build_store.py
git commit -am "Refresh the store" && git push
```

The file is served by GitHub Pages from `main`, and `worker.js` fronts it at the address
above. A push takes a minute or so to appear.

The rebuild runs by itself every hour (`.github/workflows/refresh-store.yml`), so a new release reaches the store
within about an hour without any manual step. The hourly run commits only when a new version appeared; fresh
download counts are committed on the Monday run. Run it at any time from **Actions → Refresh store → Run workflow**
(that run also commits download counts).

### Why a worker in front of GitHub Pages

The worker exists for one reason. Decky adds an `X-Decky-Version` header, which makes the
request non-simple, so the browser sends a `OPTIONS` preflight first and only issues the real
`GET` if the answer names that header. **No static host answers it:** GitHub Pages replies
405, `raw.githubusercontent` 403, and jsDelivr replies 200 but without
`Access-Control-Allow-Headers`, which the browser rejects just the same. A blocked request
leaves the store spinning forever rather than showing an error, because `Store.tsx` has no
`catch` around the fetch.

It also answers `/versions`, which Decky 3.3.1 calls to check installed plugins for updates: there it returns
`{"Plugin name": ["newest version", "sha256"]}` built from the same `plugins.json`, the shape the official store
uses. Without it Decky rejects the answer and never offers an update.

Sorting is the store's job too: the Store tab asks for `?sort_by=name|date|downloads&sort_direction=asc|desc`,
and the worker sorts by the `created` and `downloads` fields `build_store.py` writes (date means the plugin's first
release, as in the official store). Download counts are as of the last run of `build_store.py`.

The worker reads whatever `plugins.json` currently says, so a plugin release never needs it redeployed; only a
change to `worker.js` itself does. `node --test worker.test.mjs` checks it against this repository's `plugins.json`.

### What `plugins.json` has to get right

Three details, all handled by the generator:

- **`artifact`** must be present on every version. Without it Decky falls back to the official
  CDN, which does not have these plugins.
- **`hash`** is the SHA-256 of the zip and is verified after download; a mismatch refuses the
  install.
- **`name`** must match `plugin.json` exactly, because that is how Decky matches an installed
  plugin against a store entry when it checks for updates.

## Development

`python -m unittest test_build_store.py` checks the script and `node --test worker.test.mjs` checks the worker.
