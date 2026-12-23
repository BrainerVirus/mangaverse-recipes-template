# MangaVerse family registry

Use one public repository per provider family. The included `fixture-html` is
synthetic. The sample key was discarded and the sample Pages address is a placeholder.

## Publish

1. Fork or copy the template, rename it and use `main`. In `family.json` set
   `name`, stable unique registry, publisher and key IDs, and the exact public
   HTTPS Pages `baseUrl` including the trailing slash.
2. Replace `recipes/html-fixture.recipe.json` with SDK v1/v2 JSON recipes.
   Use unique provider IDs and simple filenames. Remove `signed/fixture-html.json`
   when dropping the fixture. Remove old bundles when removing providers.
   Increase the family-wide `revision` on each changed release, including reverts;
   clients reject rollback and conflicting digests at the same revision.
3. [Generate keys and set the Actions secret](keys/README.md). Commit the public key.
4. With Node 24, run `npm ci --ignore-scripts` and `node scripts/validate.mjs`.
   Pull requests validate without secrets. Enable **Settings → Pages → GitHub Actions**,
   protect main, then merge or run the workflow on main. It signs, verifies and
   uploads a Pages artifact. The deployed `index.json` is authoritative; CI leaves
   the checked-in example unchanged.
5. Check the deployed registry and publish its fingerprint independently. Share
   the Pages URL. Users can choose **Add to web app** or **Add to desktop app**,
   compare fingerprints and review permissions before confirming. To import the
   family in a registry-capable client, use the absolute Pages `index.json` URL.
   App versions without link support can import a `signed/<id>.json` URL manually.

## Daily source check

`.github/workflows/source-health.yml` tests every recipe against its real site once a
day and keeps one issue per broken source, assigned to the repository owner. It needs
Issues and Actions turned on, and no secret.

- Two failed runs in a row open an issue. Later runs comment on it when the failure
  changes, or once a week. The next pass closes it.
- **The recipe needs a fix** means the site answered but the recipe could not read it.
  **The site cannot be reached from GitHub** means no answer or a refusal. Some sites
  block GitHub's servers and still work for readers, so open the source in the app first.
- Close an issue as **not planned** to mute that kind of failure for that source.
- The test searches for `one`. To use another text, add `source-health.json`:
  `{ "demo.recipe.json": { "query": "a title" } }`. Do this when the default search
  finds nothing, or finds a title with paid chapters.
- Recipes on example hosts, such as the fixture, are skipped.
- One source gets 15 minutes and all sources together 70. A source left over is not
  tested, its issue stays as it is and the workflow run fails. Another source is first
  every day.
- GitHub turns off scheduled workflows after 60 days without repository activity. After
  45 days without a commit the check opens a reminder issue. Push any commit to keep it
  running. If it already stopped, use **Actions → Source health → Enable workflow**.
- Forks start with scheduled workflows off. Enable the workflow once in a fork.

To test one recipe on your computer: `node scripts/recipe-test.mjs recipes/<file>`.
Needs Node 24, no `npm ci`.

The workflow, `scripts/source-health.mjs`, `scripts/recipe-test.mjs` and its licenses file
are generated. Update them from a MangaVerse checkout with
`pnpm recipe:health-kit <this repository>`.

## Wire format

`registry-import.ts` reads `name`, `registryUrl`, `publisherKeys`, and `entries`.
Each entry has `name`, `manifestUrl` and a v2 descriptor. `manifestUrl` equals
`artifactLocator` and serves the raw recipe. For individual installs,
`recipe-install.ts` accepts `{descriptor, recipe, publisherKeys}`. The app derives
the provider manifest itself. `installUrl` (bundle), `fingerprint` (full) and
`displayFingerprint` (grouped, also used for `fp`) are Pages conventions outside
the signed descriptor. The links assume client route support. A same-site
fingerprint alone cannot establish publisher identity.

`scripts/sdk.mjs` is a generated ESM snapshot from MangaVerse
`dc7357572328262d093471a0d0ca19e0c56fc36e` (esbuild 0.28.2, Node platform,
external `zod` and `tldts`). It includes the SDK recipe schema and canonical
SHA-256 digest, plus descriptor parsing, agreement, signing bytes and fingerprint
helpers from `registry-signatures.ts`. Verify the checked-in example with
`node scripts/sign.mjs --verify`. CI runs `node scripts/sign.mjs` with the secret
before verifying. Verification checks the local public key, signatures, recipe
digests, bundles and index; device trust and revocation remain client decisions.

## Source policy

The 2026-12-20 policy guidance calls for declaring clearance needs where supported,
GET-only web access for approved sources, and user-assisted desktop clearance once
per domain. The checked-out `docs/overhaul/05-providers.md` excludes circumvention
and spoofing. The current strict schema has no generic clearance field. Document
requirements in the family README until supported; never distribute cookies,
credentials or bypass code.

**Platform boundary (Web vs Desktop):** Signing a family registry does not grant
web gateway approval. The Electron desktop app runs any user-installed recipe
directly from the user's own IP with no account required. The invite-only web
app's shared Cloudflare gateway proxies only MangaDex and reviewed, owner-signed
official families that pass Cloudflare Worker egress; third-party community
families and datacenter-blocked sources remain **Desktop only** on web.
