# Repository Guidelines

## Project Overview
This project is the admin backend for one or more downstream IIIF sites (Canopy or similar), deployed entirely on AWS. **A collection is the unit of everything**: each downstream site is driven by one curatorial collection, consuming that collection's IIIF documents and its own search index.

A SAM application (`app/aws/template.yml`) provisions a source S3 bucket and an output S3 bucket (`*-iiif`). An S3-triggered Lambda (`app/aws/lambdas/iiif-image/`) converts uploaded source images to pyramid TIFFs (Level 2) for use by `samvera/serverless-iiif` (a nested SAR application). serverless-iiif downloads the whole TIFF for every tile, so the TIFFs are JPEG-compressed (quality under 90; the Lambda's comments say why) and carry `width`/`height`/`pages` S3 metadata so it never has to probe them. It skips a source whose TIFF already exists, as the A/V transcoder skips an asset whose `media.json` is already `ready`: a source key never gets new content, so an upload event for finished work is the same file arriving again, as when a restore copies a bucket back. To convert again on purpose, delete the output first. `app/aws/lambdas/manifest/` exposes the whole CRUD and query API behind API Gateway + Cognito. `app/aws/lambdas/public-search/` is the one unauthenticated route, the search a consuming site calls, reachable only through `IIIFDistribution` (see **Public search route**). `app/aws/lambdas/publish/` is the task worker for the publish state machine. A Next.js frontend (`ui/`) talks to them: a static export, served by the stack itself through `AdminDistribution` (see **The admin UI**).

Understory is released as versioned, packaged templates, and each instance (NU's production, or another institution's) runs one from an instance repo of configuration and branding (see **Deploying** and `RELEASING.md`).

### Priorities

When a choice trades them off, this app favours **performance, usability and S3 storage** over the highest possible asset quality. The derivatives it makes are for viewing, not archival masters. The pyramid TIFFs, for example, are JPEG at quality 85 rather than lossless: one 184-megapixel map went from 404MB to 56MB, and its tiles from timing out to loading.

### The two spaces

The IIIF bucket holds two parallel, self-consistent IIIF spaces. A document under `working/` links only to other `working/` documents, and the same for `published/`:

```
working/presentation/manifest/{workId}/manifest.json
working/presentation/collection/{slug}/collection.json
working/presentation/collection/index/collection.json     ← root register
working/showcase.json                                      ← pre-auth sign-in sample
published/presentation/…                                   ← the same shapes, published URLs
internal/import-status/{workId}.json                       ← operational, not public
internal/publish/{slug}/status.json
internal/publish/{slug}/{runId}/{plan,batches/N}.json
image/{workId}/{n}.tif                                     ← never duplicated by publishing
av/{workId}/{assetId}/{index.m3u8,…,media.json}            ← likewise; see Audio and video
```

Because each space describes its own URLs, **publishing is a URL-rewriting transform, not a copy** (`app/shared/publish.js`). Both the draft and the published twin are retrievable at their own `id`. The cost is that S3 ETags are useless for "has this changed?", which is why content hashes are computed and recorded explicitly.

`IIIFBucketPolicy` grants `s3:GetObject` on `working/*`, `published/*` and `av/*` only, to the **CloudFront service principal** rather than to `*`, conditioned on the distribution's `AWS:SourceArn`. The bucket itself blocks all public access. **Drafts stay anonymously readable on purpose** — Clover fetches manifests unauthenticated, and "published" means "in the consuming site's feed", not "visible" — but they are readable *through `IIIFDistribution`*, not directly from S3, so the cache and the CORS response headers cannot be bypassed. `internal/*` is excluded, and `image/*` need not be readable at all because serverless-iiif reads the TIFFs through its own role.

## CDN

Three CloudFront distributions, all created in every stack including dev. Only
the aliases, the certificate and the Route53 records are conditional
(`BaseDomainName`/`CertificateArn`/`HostedZoneId`), so a dev stack exercises the
same origins, cache behaviours and CORS headers as staging — it just reaches
them at a generated `*.cloudfront.net` name. All three are stack outputs
(`IIIFEndpoint`, `ImagesEndpoint`, `AdminUrl`), because those names are opaque
and there is otherwise no way to find them. The third, `AdminDistribution`,
serves the admin UI (see **The admin UI** under Deploying).

`ImagesDistribution` fronts serverless-iiif, which since v5+ ships no
distribution of its own. The cache key is the **path only** — the IIIF Image API
encodes the whole request there, so anything else would just fragment the cache
— and Accept-Encoding is deliberately excluded because tiles are already
compressed.

> **`info.json` must name the distribution, or images bypass the CDN.**
> OpenSeadragon derives every tile URL from `info.json`'s `@id`, and
> serverless-iiif builds that from `ForceHost`, else the `X-Forwarded-Host`
> header, else `Host`, which behind CloudFront is the Function URL's own.
> `ForceHost` cannot be `!GetAtt ImagesDistribution.DomainName`: that
> distribution takes the SAR app's `FunctionDomain` as its origin, so pointing
> back at it is a CloudFormation cycle. So:
> - **With a custom domain**, `ForceHost` is the custom hostname (a parameter,
>   so no cycle), and the distribution's other, `*.cloudfront.net` name cannot
>   leak into a cached `info.json`.
> - **Without one**, `ImagesHostFunction` (a CloudFront Function) copies the
>   viewer's `Host` into `X-Forwarded-Host`, and the behaviour's origin request
>   policy, the managed `AllViewerExceptHostHeader`, forwards it. The cache key
>   stays the path.
>
> This replaced the `ImageApiForceHost` parameter, which made a stack with no
> custom domain deploy twice to learn its own hostname. Checked on
> `mat-dev-understory`, 2026-11-17: with `forceHost` unset on the function, an
> uncached `info.json` advertised the distribution's host.

### Image API version: 3

`IMAGE_API_BASE_URL` (and the UI's `imageApiUrl`, in `/config.json`) end in **`/iiif/3`**.
serverless-iiif serves both `/iiif/2` and `/iiif/3` from the same TIFFs; the
path chosen is the version every service id, `info.json` and request we write
carries. It was `/iiif/2` until 2026-09-30, apparently an early default, and
nothing depended on it: every consumer reads the version from our own
`info.json` (`detectImageApiVersion`, `canvasAssets.js`). Existing data was
discarded rather than migrated, and a work written against `/iiif/2` still
resolves, because the server still answers there.

The Presentation `@context` does not settle this: Presentation 3 can reference
an `ImageService2`. v3 was chosen to match our manifests and NUL's, and for
`max` and `^`. Two v3 rules then matter, and both were measured on our server:

- **A size bigger than the region needs `^`**, and v2 has no `^` at all
  (`^!300,300` on `/iiif/2` is "Invalid size"). Write it as **`%5E`**: our
  server refuses a bare `^` from a client that does not encode it, such as curl.
- **serverless-iiif refuses `!w,h` whenever the BOX exceeds the image on either
  side**, even when the fitted result is a downscale:
  `!3000,2000` on a 2326×2295 image is a 400 on `/iiif/3` and 2027×2000 on
  `/iiif/2`. That is also NUL's long-standing poster bug (`!300,300` on a
  320×240 frame). It looks like a server bug worth reporting upstream.

So nothing we write passes a source's size through. `safeImageRequest`
(`app/shared/imageRequest.js`) turns any copied request into the exact width it
would have produced, capped at our image (`{W},`, or `max`). And the UI's
fixed-size tiles go through `imageRequestUrl` (`ui/src/lib/canvasAssets.js`),
which adds `^` only to requests for **our** service. A source's service in an
import preview could be v2, where `^` is invalid.

`IIIFDistribution` fronts the IIIF bucket over OAC. **Both spaces are routed
through it; only `published/` is cached by it.** They are path segments under
one `IIIF_BASE_URL`, not separate hosts, so there is one distribution either
way. `working/*` gets a zero-TTL behaviour — every save is followed almost
immediately by a read that has to see it, so any TTL there reads as "the save
did nothing". Working documents are fetched by the browser (Clover previews, the raw
manifest link), not by the admin UI's data layer, which goes through the API.

It also carries **`search/*`**, the public search route, to a second origin:
`PublicSearchFunction`'s Function URL, signed through its own OAC (type
`lambda`). That is not a space and nothing under `search/` is in the bucket; it
is there so a site reads documents and searches from one host. Its cache policy,
`PublicSearchCachePolicy`, is the stack's **one custom cache policy**. Every
other behaviour uses a managed one, because custom policies are capped at 20 per
account (adjustable; 3 in use on 2026-10-05). None fits here: results vary by
query string, and every managed policy that keys on query strings also keys on
`Host`, which CloudFront then forwards, and a Function URL refuses a `Host`
that is not its own.

### Hostnames

Three names, all derived from `ProjectName` under `BaseDomainName` and all
covered by the one `*.<base>` certificate:

| Host | Fronts | Resource |
|---|---|---|
| `iiif-<project>.<base>` | the IIIF bucket (documents) | `IIIFDistribution` + `IIIFDnsRecord` |
| `images-<project>.<base>` | serverless-iiif (the Image API) | `ImagesDistribution` + `ImagesDnsRecord` |
| `admin-<project>.<base>` | the admin UI (`UiBucket`) | `AdminDistribution` + `AdminDnsRecord` |

All three are plain CloudFront aliases with Route53 alias records, written only
when `HostedZoneId` is set (`ManageDns`). With the zone managed elsewhere, point
each name at its distribution's `*.cloudfront.net` domain by hand.

**Choose the domain before publishing anything.** Every IIIF id embeds its host,
and the app only recognizes ids under its own `IIIF_BASE_URL`, so adding or
changing a domain later changes every published URL. A stack without one keeps
its generated names for the life of its distributions, and a stack recreated
from scratch gets new ones.

> **Until 2026-11, the admin hostname was an `AWS::Amplify::Domain`.** Amplify
> keeps that name on a CloudFront distribution of its own, and CloudFront
> refuses an alias another distribution holds, so a stack that had one must
> delete its Amplify app before `AdminDistribution` can take the name (see
> **Moving NU's stacks**).

The key and id builders take a `space` that defaults to `working` (`app/shared/space.js`), so every caller but the publish pipeline is correct without passing one. An unknown space throws rather than building a key nobody serves.

### One collection per work

A work belongs to **exactly one** collection, recorded in its `partOf`. There is no uncollected state: creating a work names a collection, and changing it is an explicit Move. This is what makes per-collection publishing well defined — with a work in several collections, "publish this collection" has no single answer for a shared manifest.

## UI Structure

Routes are folders under `ui/src/app/` (the Next.js App Router). Everything
signed-in sits in the `(app)` route group, whose layout wraps every page in
`AuthGate` and `AppShell` (`ui/src/components/AppShell.jsx`). `AppShell` owns the
brand bar, the page container, the band carrying the "Understory" wordmark and
the section switcher, and the instance's footer. Screens render as its `children`
and must not draw chrome of their own.

Each route's `page.jsx` is a thin wrapper around a screen in `ui/src/screens/`.
The folder is `screens/`, not `pages/`: Next reserves `src/pages/` for its older
Pages Router and tries to serve every file in it as a route.

The brand bar, in the accent colour (`--brand-bar-bg`), carries the
institution's mark on the left: the instance's `branding/header.html`, or its
`InstitutionName` when it has none. The session strip sits in the wordmark band
— `Signed in as <email> | Sign out`, with sign-out as an underlined
link rather than a button, because it is site chrome and should not compete with
the page's own controls. The email comes from the ID token's `email` claim
(`AuthGate`): the pool sets `UsernameAttributes: [email]`, so Cognito's own
`username` is an opaque UUID, and `signInDetails.loginId` does not survive a
reload on a cached session.

| Route | Component | State |
|---|---|---|
| `/` | `CollectionsPage` (`ui/src/screens/`) | Built — the home page |
| `/collection?slug=…` | `CollectionWorksPage` | Built — list served from the collection documents, filter, publish panel, languages |
| `/collection/work?slug=…&id=…` | `WorkPage` | Built |
| `/collection/search?slug=…` | `CollectionSearchPage` | Built — **unlinked**; queries the live search index through the API |
| `/users` | `UsersPage` | Built — admin only, with Invite |

Anything else lands on `/` (`ui/src/app/not-found.jsx`).

**A collection's slug and a work's id are query parameters, not path
segments.** The UI is a static export, and a static export serves only the
paths it built: `/collection/[slug]` would need every slug at build time, and
slugs are made at run time. Every address is built in `ui/src/lib/routes.js`
(`collectionPath`, `workPath`, `useRouteParams`), and each page that reads
them is wrapped in `<Suspense>`, which a static export requires of
`useSearchParams`. The older path-shaped links, and `/collections`, redirect at
the edge (`AdminRouterFunction`).

There is deliberately **no all-works view**: a work belongs to exactly one
collection, so the collections list is where you start and a work is always
reached through its collection.

- **Collections** (`/`) — the home page. Lists the root collection's members;
  admins can add and delete (delete only when empty). Add branches the same way
  Add Work does — **Import Collection** (paste a source Collection URL and get
  every work in it) or **Create Collection** — via `AddCollectionModal`
  (`ui/src/components/collections/`). A collection's name links through to its
  works. Renaming is impossible by construction — the slug is the identity. See
  the Collections section below.
- **A collection's works** (`/collection?slug=…`) — create/manage the IIIF
  Presentation manifests in one collection (the `working/presentation/manifest/` prefix
  in the IIIF bucket). Laid out like a work's page:
  - a small "← Back to Collections" link;
  - a container headed by the collection's title, in the same treatment as a
    work's viewer title, holding its works as a Clover masonry grid
    (`CloverSlider`), at most 35vh tall and scrolling past that;
  - sections Works, Share and Languages, with the language toggles on the right;
  - the Works section headed by its count, "N works", with the unpublished
    count beside it.

  Each row's title shows in every visible language that it has, a line per
  language. A row has no code beside its lines when only one lane is showing.
  The Share tab carries the amber flag while any work is unpublished. The
  **Share** panel starts closed: its heading is the
  button that opens it, and its body (status, addresses, the two publish
  buttons) mounts on the first open and then only hides. Mounting is what
  fetches the publish status, so a visit that never opens it never asks, and
  staying mounted keeps a running publish polling, so its finish still refreshes
  the list with the panel shut. The page header's unpublished count is the
  at-a-glance summary, and comes from the works list, not the panel.
- **A work** (`/collection/work?slug=…&id=…`) — edit one work and preview it
  via Clover Viewer. Its sections are Assets, Metadata, Layout, Linking and
  Share. Share holds the published manifest URL and its copy button. While the
  work has no published copy, Share says it must be published first and its tab
  carries an amber flag. Assets are uploaded per-work through `AssetDropzone`, which
  writes to the `image/` prefix of the **source** bucket (not the IIIF/output
  bucket) — that upload is what feeds the `iiif-image` Lambda's pipeline. The
  Cognito authenticated role's IAM policy scopes `s3:PutObject`/`s3:GetObject`
  (plus `s3:AbortMultipartUpload`, for cancelling) to `image/*` and `av/*`; the
  bucket root is intentionally not writable (or listable) from the UI. A file
  over 5MiB goes up as a multipart upload, which needs `POST` and `DELETE` in
  the source bucket's CORS rule as well as `PUT`. Without `POST` it fails
  before sending anything, as a bare "Network Error".
- **Users** (`/users`) — lists the Cognito user pool and assigns roles and
  collection grants. Admin-only, hidden from the section menu for everyone else.
  See "Roles and permissions" below.

Sections are horizontal links on the wordmark line. With two destinations, a
dropdown cost a click and said less than simply showing them. The active
underline is painted transparent on every link so becoming active never changes
a link's height.

They are `next/link` `Link`s, and each `SECTIONS` entry carries its own
`match(pathname)`. Prefix matching cannot express what the collections tab
needs: as a prefix, `/` lights on every path, `/users` included; as an exact
match, it goes dark on `/collection`. Because the matching is ours,
`aria-current` is set by hand from the same `match`, so the tab that looks
active is the one announced as current.

Adding a section means one entry in `SECTIONS`, its `match`, and one route folder
under `ui/src/app/(app)/`.

**Every page renders inside `PageReady`** (`ui/src/components/PageReady.jsx`),
which holds the page body hidden until everything on it has loaded, then shows
it in one piece. Without it each panel drew itself as its own request landed —
a blank heading, "0 works", the publish panel's green "Everything is
published" before its status was known. The header and nav never wait; only
the body does, and a spinner appears only past 400ms.

- The page passes its own first load as `ready`. Anything nested that fetches
  on mount calls `useReportReady(settled)` (`ui/src/lib/pageReady.js`) —
  `CollectionImportBanner` and `AssetDropzone` do today, and `PublishPanel`'s
  body does too, though it mounts on first open, after the gate has opened, so
  it never holds the page.
- Report the **first** load settling, success *or* failure: an error is
  content. The gate opens once and never closes, so refreshes after that must
  keep the old content up until the new arrives rather than flipping back to
  "Loading…" — the works list and the work page both do.
- Content is mounted while hidden, not deferred, so the wait is the slowest
  request, not the sum. A participant that never reports is revealed anyway
  after 10s, so a bug cannot become a blank page.
- Images are deliberately not waited on: thumbnails and Clover tiles fill in
  after the page appears, inside fixed-size boxes, so nothing shifts.

`ui/src/lib/api.js` holds the Amplify configuration, the endpoint bases,
`apiFetch` and `manifestApiUrl`. The bases come from `/config.json`, so they
are set at run time: `initializeApi()` loads the config, assigns the `let`
exports (`MANIFEST_API_BASE` and its siblings) and configures Amplify.
`AuthGate` awaits it before rendering anything, so every screen reads the
assigned values. An ES module export is a live binding, so this holds for any
importer that reads a base when it runs, never at its own module scope.
`getConfig()` (`ui/src/lib/config.js`) serves everything else the same way:
the buckets, the Image API base, the branding.

### Next.js specifics

- **A static export, with no server** (`output: "export"` in
  `ui/next.config.mjs`). Every screen is a client component: tokens live in the
  browser, so `AuthGate` holds each page until it knows the session, and the
  build prerenders only its spinner. No feature needs a server: there are no
  `redirects()` (the edge does them) and no dynamic path segments (see the
  routes above). `npm run build` writes `out/`, which `scripts/build.sh` ships
  as `UiLayer`.
- **The page title is the instance's**, rendered by `AuthGate` as a `<title>`
  (`Understory · <InstitutionName>`). The root layout sets none, because Next
  re-applies a metadata title on every navigation, over the instance's.
- **Clover only through `ui/src/components/CloverViewer.jsx`** (the Viewer) and
  `CloverSlider.jsx` (a collection's thumbnail strip), which load it with
  `next/dynamic` and `ssr: false`. The package is `@nulib/clover`, pinned at
  4.9.3; it replaced `@samvera/clover-iiif` (3.x, deprecated), whose
  OpenSeadragon touched `document` on import. Do not go below 4.9.3: earlier
  versions export ESM with no `default` condition, and `next build` fails on
  the `require.resolveWeak` lookup `next/dynamic` adds
  ([nulib-ds/clover#415](https://github.com/nulib-ds/clover/issues/415)).
  `npm run dev` runs Turbopack and does not show the failure.
  - Every viewer is the package's default export, the Viewer, in its
    `Document` template (`@nulib/clover/templates`), which `CloverViewer.jsx`
    passes. That is a toolbar, page thumbnails down the left and the pages in
    one column. Its options are props, shared in `ui/src/cloverTheme.js`.
    Document has no `header` option: its toolbar shows the work's title, in
    the viewer's language, and its provider.
  - The strip is `Items`, standalone, the successor to 3.x's `Slider`. Its
    links go to each member's `homepage`, else its id, which for us is manifest
    JSON, so `CloverSlider` stops the click and hands it to `onSelect`.
  - `@nulib/clover/styles.css` and `templates.css` (the latter holds Document's
    styles) are imported in `layout.jsx` with the other global sheets. It sits in `@layer clover`, so unlayered rules in `App.css`
    win over it.
  - Its colours come from `--clover-color-*` custom properties, set from the
    Radix theme in `App.css`'s token block, not from a theme object.
  - The work page passes its Language choice to the Viewer's `language` prop.
- **A URL change that should not re-render the route goes through
  `window.history.replaceState`**, which Next keeps in step with `usePathname`
  and `useSearchParams`. Router navigation fetches the route's payload and
  remounts the page. Two places rely on it: the `?q=` filter, which would
  otherwise do that per keystroke, and a Move, where navigating to the new
  slug would remount `WorkPage` and reload Clover. The slug is read from
  `useSearchParams`, so it follows the replaced URL by itself.
- **`prefetch={false}` on list links.** Next prefetches every link on screen:
  two links on each of 50 rows in the works table, each a request to the CDN
  for a page nobody may open.

`AssetDropzone` also takes audio and video, which go to the source bucket's
`av/` prefix instead — see **Audio and video** below.

## The works list

`GET /collections/{slug}/works` is served from the collection's two leaf
documents, `working/…/collection/{slug}/collection.json` and its `published/`
twin, read in the Lambda, which then filters and pages
(`listCollectionWorks`, `app/shared/worksList.js`). No search index is
involved, so curators browsing never wake OpenSearch, and because S3 reads see
the latest write, a save is on the list the moment it returns.

A member's `label` is the work's title in every language its manifest has, not
one string (`asLanguageMap`, `app/shared/language.js`), in the working leaf and
in the published one. That is what lets the works list, and any consumer of the
collection, show a title in the reader's language. Leaves written before this
carry a single `none` title until the work is next saved or
`POST /collections/reindex` runs.

Each working member carries three extension terms beside `id`, `label` and
`thumbnail` (all in `app/shared/collection.js`):

| Term | What it is |
|---|---|
| `CONTENT_HASH_KEY` | sha256 of the manifest's stored bytes, as they are now |
| `ITEM_COUNT_KEY` | the canvas count |
| `THUMBNAIL_SERVICE_KEY` | the first canvas image service, which the list draws. Not `thumbnail`: a work built in the UI has none, because its canvases carry no thumbnail of their own. |

All three are derived from the manifest, so reindex recomputes them and the
rule about collection state (see **Collections**) holds. None of them reach
published output, because the published leaf is built from the run's own
results, not from the working leaf.

**A row's status is the publish diff.** The published leaf's members carry the
hash of the working bytes each live copy was made from, so new / changed /
published is `planPublish` run over the two leaves. That is the same function
the publish run uses, so a row's badge and what pressing Publish would do to it
cannot disagree. A member with no recorded hash reads as `changed`, the safe
direction: a work wrongly shown as unpublished costs a click, but one wrongly
shown as published is never republished.

**Every save rewrites its leaf.** `writeManifest` (`store.js`) is still the
single manifest writer. After the PUT it refreshes the work's member entry
through `reconcileQuietly` (`collectionStore.js`). That makes every edit a
read-modify-write of one shared object, so leaf and root writes are
conditional. The read records the ETag, the write sends `IfMatch` (or
`IfNoneMatch: "*"` for an object that did not exist), and a 412 or 409 re-reads,
re-plans and retries up to five times, jittered. Creating and deleting a
collection, and the collection import's `WriteCollection`, write the root the
same way (`updateRoot`), and re-check their preconditions against the root as
it is at that moment.

`skipCollection` on `writeManifest` is for a write that a later one supersedes:

- the import walk's per-canvas writes, whose last write does the one refresh;
- a membership change, whose caller reconciles itself with the returned hash,
  because only it knows the collection being left (`previous`);
- every write from the collection import, which must never touch the leaf
  per work.

The filter is a normalized token match on the label, in any of its languages:
case and accents are folded, every word must appear, and rows stay in the
leaf's own label order.
There is no typo tolerance, where the index's `fuzziness: AUTO` had some. If
richer admin search (metadata, full text) is ever wanted, bring it back as a
deliberate search feature that accepts a cold start, not as something the list
page depends on.

A member is about 600 bytes, so a 5,000-work leaf is roughly 3MB, read
in-region. The size objection that once kept the list off the leaf was about the
browser downloading it, and the browser still gets one page.

> **This replaced a working search index** (`{prefix}._working`), maintained
> write-through on every save with `?refresh=wait_for`. Keeping it usable needed:
> - a pinned `refresh_interval` (the shared OR1 domain's floor is 5s, and a
>   create asking for less is refused outright, which once left a stack with no
>   index and an empty list);
> - per-request bookkeeping of which write waited;
> - a Painless scripted update in the publish run, which OpenSearch Serverless
>   cannot run.
>
> Its only readers were the works list, the sync counts and that scripted
> update, and it only ever searched `title`. A stack deployed before the change
> still has an orphaned `{prefix}._working` index on the domain. Nothing reads or
> writes it, and it can be deleted by hand.

## Search index

Only the published side has indexes: one per collection, per publish run,
behind a stable alias a downstream site points at. Names are built in
`app/shared/search.js`:

```
{prefix}.{slug}._pub.{runId}   one run's frozen output
{prefix}.{slug}                alias -> whichever pub index is live
{prefix}.{slug}._staged        alias -> a candidate awaiting its flip
```

They are per collection because that is what makes an alias flip atomic for one
collection without touching another's.

Two naming rules, both of which a test exists for:

- **Reserved segments start with `_`, and segment counts differ.** This mattered
  most for the retired working index: without the `_`, `{prefix}.working` was
  also the live alias of a collection named "Working". The names stay as they
  are, because live aliases are what consuming sites point at.
- **`.` separates the parts, not `-`.** A slug is `[a-z0-9-]+`, so with a hyphen the staged alias of `my-coll` and the live alias of `my-coll-staged` are the same string.

Candidate writes never wait for a refresh, because nothing reads a candidate
until its alias flip. Bulk writes use `update` + `doc_as_upsert`, never
`index`, so a retried batch merges into what an earlier attempt wrote rather than
replacing it.

The published document carries only `manifestId`, `title`, `thumbnails` and
`itemCount`, nothing about how this app works. `thumbnails` is there because a
site rendering a result list would otherwise have to fetch every manifest to
draw it.

### OpenSearch Serverless (NextGen)

Every stack provisions its own collection (`SearchCollectionGroup`,
`SearchCollection` and three policies in `template.yml`) rather than borrowing a
shared domain. Each stack is isolated, there is no shard budget to share, and no
post-deploy policy edits are needed on someone else's resource.

**It scales to zero.** After ten minutes with no request, indexing and search
capacity each drop to 0 OCUs. The next request waits about 10s while capacity
comes back, queued rather than refused. Billing is per OCU-second
($0.24/OCU-hour for indexing and for search in us-east-1, checked 2026-10-02),
plus storage. `SearchMaxOcu` caps capacity, and so caps spend.

**What wakes it:** a publish run, the alias flip, the unlinked search page
(`/collection/{slug}/search`, below), and a public search that misses the edge
cache (**Public search route**, below). No other page load touches it. The publish panel's status read (`GET /collections/{slug}/publish`)
used to ask OpenSearch which index each alias named. On a scaled-to-zero
collection that billed ten minutes of capacity per page view, and held the page
through the cold start. It now reads a copy in S3,
`internal/publish/{slug}/aliases.json` (`aliasStateKey`), written by the only
two things that move an alias, each from what it just read or did: `Finalize`
records the candidate it staged, before the status says "succeeded", and the
flip route records the live index it made. OpenSearch stays the truth: the flip
reads the aliases there, never the copy, before acting, and rewrites the copy
from that read even when it then refuses. So a copy left stale by a write that
failed after its alias moved is corrected by the next flip attempt, and can
only ever have shown a stale message, never caused a wrong flip. `Finalize`
retries twice for the same reason. A stack with live aliases but no copy (one
published before this) shows nothing staged or live until its next publish.

**Seeing what is in an index:** `/collection/{slug}/search`, a deliberately plain
page linked from nowhere, queries the collection's LIVE alias through
`GET /collections/{slug}/search?q=` (`searchRoutes.js`). The route runs as the
stack's own role, so nobody needs access to the search collection themselves:
being an IAM admin is not enough on Serverless, whose data access policy names
only this stack's own roles, never a person's. It builds the query itself from a plain string
(`buildPublishedSearch`), never accepting query DSL. Its empty search lists
every document with the total, which answers "did it publish?", and it says
which run's index answered. Each query can wake the collection, so the page
searches on submit, not per keystroke. **Next step:** a proper way to see into the indexes and administer them
(list, count, remove leftovers), designed deliberately rather than by granting
each developer access to the collection.

**Access needs three things, and each alone gets a 403:**

- the IAM actions `aoss:APIAccessAll` *and* `aoss:DashboardsAccessAll` on the
  collection;
- a data access policy naming the role (`SearchDataAccessPolicy`). It names two
  principals: `ManifestFunctionRole`, which `PublishFunction` shares for exactly
  that reason, and `PublicSearchFunctionRole`, which may only read;
- a network policy (`SearchNetworkPolicy`). It is public-routable, but every
  request is SigV4-signed and checked against the other two.

A new or changed data access policy can take a minute to apply, so a publish
straight after the first deploy may 403 once.

**Requests:** `OPENSEARCH_ENDPOINT` is the per-collection endpoint
(`{collection-id}.aoss.{region}.on.aws`, `!GetAtt SearchCollection.CollectionEndpoint`),
so the hostname names the collection. The per-account endpoint would need a
signed `x-amz-aoss-collection-name` header on every request instead. The signer
uses service `aoss`, and adds the `x-amz-content-sha256` header Serverless
requires. Index creation sends no shard or replica settings, because Serverless
manages both.

**Names are capped.** The collection is named after the stack (3–28
characters), and the group and policies after the stack plus a suffix (at most
32), unless `SearchCollectionName` names them instead. A stack name longer
than 27 characters therefore needs `SearchCollectionName`, set on the first
deploy: changing it later replaces the collection. Left empty, it keeps the
names every stack had before it existed.

> **Not yet verified against a live collection** (`CollectionEndpoint` returning the
> `on.aws` hostname is: checked on `kdid-dev-understory`, 2026-10-02):
> - that a multi-action `_aliases` call is still atomic on Serverless (the call
>   itself works, and so does the `GET /_alias/{prefix}.{slug}*` wildcard read:
>   a live flip succeeded on `kdid-dev-understory`, 2026-10-02);
> - that a duplicate create still reports `resource_already_exists_exception`,
>   which `createIndexExclusive` relies on to refuse a rival run;
>
> The first publish and flip on a deployed stack is the test.

**Moving a stack off the shared domain:**

1. Drop `OpenSearchDomainName` and `OpenSearchEndpoint` from
   `parameter_overrides` in the stack's SAM config. They no longer exist, and
   CloudFormation refuses overrides for parameters a template does not declare.
2. Deploy.
3. Run one IIIF publish, then one search-index flip, per collection. The new
   collection starts empty, while the published S3 documents are untouched. A
   run re-indexes every member whether or not it changed, so one run rebuilds
   the whole candidate.
4. Delete the stack's `{prefix}.*` indexes (`_working` included) from the shared
   domain. Nothing reads them any more.

**Linting:** the cfn-lint bundled with SAM CLI 1.148 predates collection groups,
so `sam validate --lint` reports `AWS::OpenSearchServerless::CollectionGroup` as
nonexistent and `CollectionGroupName` as invalid. Both exist in the
CloudFormation registry (`aws cloudformation describe-type`). Lint with a
current cfn-lint instead: `uvx cfn-lint@latest app/aws/template.yml`.

### Public search route

A consuming site searches a collection at
`{IIIF_BASE_URL}/search/{slug}?q=&from=&size=` (the `PublicSearchUrl` output;
`consumes.search` on the status route; the panel's **Search API** row once the
index is live). It is the only unauthenticated way into the stack, so each of
these is deliberate:

- **The slug, never an alias or index name.** The function builds
  `{prefix}.{slug}` itself, so the route can only read what a curator has
  flipped live. Accepting a name would accept any index expression: `*` or
  `a,b` searches several indexes, and `….slug._staged` reads a candidate before
  its flip. `publicSearchSlug` validates against the slug pattern before the
  slug reaches OpenSearch. The alias is no longer shown to curators at all,
  because no site needs it.
- **Its own function, `PublicSearchFunction`** (`app/aws/lambdas/public-search/`),
  not a route on `ManifestFunction`, whose role writes S3, deletes indexes and
  manages users. Its role is **read-only** in `SearchDataAccessPolicy` and has no
  S3 access, so the worst a bug there can do is read search data that is
  already public in `published/`. `ReservedConcurrentExecutions: 10` caps it;
  past that a request gets a 429.
- **Only through `IIIFDistribution`.** The Function URL takes `AWS_IAM`, and
  the only principal allowed to invoke it is CloudFront on behalf of that
  distribution. A direct request is a 403, so nothing bypasses the cache, the
  same rule the bucket follows. It needs both `lambda:InvokeFunctionUrl` and
  `lambda:InvokeFunction` (the latter `InvokedViaFunctionUrl`).
- **Cached at the edge** by path plus `q`, `from` and `size` only, so junk
  parameters neither split the cache nor reach the function. Results carry
  `s-maxage=3600`, and the flip invalidates `/search/{slug}*` (one path, best
  effort, caller reference `flip-{liveIndex}` so a retry reuses it). A visitor's browser
  keeps a result for 60s, which no invalidation reaches.
- **Our response shape, never OpenSearch's:**
  `{q, from, size, total, hits: [{manifestId, title, thumbnails, itemCount}]}`.
  No work id, no score. Adding a field is only ever an addition; a site bound
  to `_source` would break whenever the index changed. A collection that does
  not exist and one never flipped are the same 404, so the route cannot list
  collections. Every response is `X-Robots-Tag: noindex`.

Two costs accepted with it:

- **Cold starts are visible to the public.** The first search after ten idle
  minutes waits ~10s. The fix is paying for capacity around the clock.
- **Cache misses can keep the collection warm.** Each one can bill ten minutes
  of capacity. Reserved concurrency and `SearchMaxOcu` are the ceilings; a WAF
  rate rule on the distribution is the next step if traffic ever needs it.

Only `title` is searchable. Searching more (metadata, summary) is planned, and
needs no migration: every publish builds a fresh index, so a new mapping takes
effect on the next run, and the route's contract does not change.

> **`IIIF_BASE_URL: ""` on `PublicSearchFunction` is load-bearing.** It
> overrides the Global, which names `IIIFDistribution`, which names this
> function's URL as an origin: inheriting it is a CloudFormation cycle. **cfn-lint
> does not catch it**, even with the SAM translator installed. Checked by
> transforming the template with `samtranslator` and walking its references.

> **Not yet run against a live stack.** Verified by the unit tests, esbuild,
> `sam validate` and cfn-lint only. The first deploy is where the OAC-signed
> Function URL, the read-only data access grant and the cache policy meet AWS.

## Publishing

Two deliberate user actions, and the order is the point:

1. **Publish IIIF assets** runs `PublishStateMachine`. It rewrites every member of the collection into `published/` **and** builds the candidate search index from exactly the bytes it wrote, pointing `{prefix}.{slug}._staged` at it.
2. The curator rebuilds their static site from the published assets.
3. **Publish search index** is then a single atomic multi-action `_aliases` call.

The candidate is built in step 1 on purpose. Building it at flip time would index whatever the working documents held by then — including edits made during step 2 — which re-opens exactly the drift the two steps exist to close.

The pipeline is an **inline Map**, not a Distributed Map: `Plan` writes the work list to S3 and emits only batch indices, so the state payload stays kilobytes against the 256KB limit. That avoids `ItemReader` IAM, the `ResultWriter` payload trap, and the circular dependency a Distributed Map creates by needing `states:StartExecution` on itself. Progress is a count of batch result objects in S3 — each batch owns a distinct key, so nothing contends and a page reload picks the run back up.

Load-bearing, not incidental:

- **`WriteCollection` is built from what the batches actually did, never from the plan.** A work whose write failed is simply absent, so a published collection can never advertise a manifest that 404s. Leaf before root, mirroring reconciliation in `collectionStore.js`.
- **`Invalidate` cannot fail the run.** `published/*` is cached hard at the edge, so the run drops it — ONE wildcard path, `/published/*`, because a wildcard counts as a single invalidation path however many objects it matches and the free allowance is 1,000 paths a month *across the whole account*. Naming each object instead would spend a large collection's share of that on one run, and it cannot be narrowed to the collection anyway: manifests are keyed by work id, not by collection. The task catches its own errors, records the outcome under `cdn` on the status object, and returns normally; the state machine's `Catch` routes to `Finalize`, never `RecordFailure`. By that point every published byte is written and correct, and a stale edge cache is hygiene rather than correctness — reporting the collection as failed would be false in the direction that matters. `runId` is the `CallerReference`, so a retry reuses the existing invalidation instead of paying for a second path.
- **Each published member carries `CONTENT_HASH_KEY`** (`https://nulib-ds.github.io/understory/ns#contentHash`) — the hash of the working bytes it was made from. That is the record of what is live, it is half of the works list's status column (see **The works list**), and it is why a work edited mid-run correctly shows as changed again afterwards. **The run therefore needs no lock**, and edits are not blocked while it runs.
- **A batch writes whatever bytes it records.** It re-reads every member and records the hash of what it read, so a work planned as unchanged but edited since `Plan` is written too. Otherwise the published leaf would claim a version that was never published, and the next diff would find nothing to do.
- **A work still importing is held, not published.** `Plan` reads each member's `internal/import-status/{workId}.json` beside its manifest, and an `in-progress` one is neither written nor removed (`planPublish`'s `held`). If it was live before, its published copy is carried into the new collection and candidate index unchanged, under its old hash. If it never was, it stays unpublished. The count is `held` on the status object. This replaced an `importing` flag on the working index that was written on every import but never actually read.
- A diff journal written on every save was considered and rejected: a journal drifts the moment a write half-fails or a run dies, and nothing repairs it. Comparing durable artifacts cannot drift.
- The candidate index is created with a must-fail-if-exists PUT, so two runs starting in the same instant cannot both believe they own it.
- **Garbage collection only ever deletes an index nothing points at any more**, and never one carrying an alias — so a concurrent run's candidate is safe and a flip is safe to retry. That happens in exactly two places: the flip route deletes the index that just stopped being live, and `Finalize` deletes the candidates its own is replacing (best effort, after the status write).
- **`_staged` names one index, never several.** `Finalize` moves it with `stageActions` — off every earlier candidate and onto the new one in a single atomic call. It used to be a bare `add`, and an alias may name any number of indexes, so every IIIF publish not followed by a flip stacked another candidate behind it. The status route reported whichever OpenSearch listed last, the panel read "IIIF assets published…" after every flip, and each flip moved live search *backwards* onto an older run. Stacks deployed before the fix heal on their next IIIF publish; **do not flip one before that**, or it may go backwards once more.
- A conditional S3 write on `internal/publish/{slug}/status.json` is the run mutex.
- Alias state is read through `/_alias`, never `/_cat/indices`. On the old managed domain the latter was a cluster-monitor API a scoped policy could deny, and on Serverless its response omits fields.

**Publishing drops empty languages.** `pruneEmptyLanguageValues`
(`app/shared/publish.js`) runs on every manifest before the URL rewrite. It
takes out each language whose array is `[]` (how the UI records an emptied
language in the working copy), then whatever that leaves empty: a `summary`, a
`requiredStatement`, a canvas `label`, and a `metadata` entry without both a
label and a value. The manifest's own `label` is required, so it is pruned but
never removed. The working manifest keeps its `[]`s, and the hash recorded for
the published member is still the hash of the working bytes.

**Publishing never re-copies images.** A pyramid TIFF is the same object for a draft and a live work, and the Image API is one endpoint. Publishing moves presentation JSON only.

## Backup

Optional, per stack: `BackupSchedule` (`none`, `daily`, `weekly`; default
`none`), `BackupRetentionDays` (default 30) and `BackupAlertEmail`. Anything
but `none` has AWS Backup take periodic snapshots of the whole IIIF bucket at
05:00 UTC, into a vault of the stack's own (`<stack>-backup`). The source
bucket is never backed up: originals are not kept (see **Priorities**). How
to turn it on, check it and restore is in `instance-template/README.md`,
"Backups", because instances are what turn it on.

It is a safety net for two cases only: the bucket's files are deleted, or a
bad release damages the documents and the whole bucket is easier to put back
than repair. It is not undo for a single edit, and nothing in the app reads a
backup or an old version. Load-bearing:

- **Versioning is on only while backup is, because AWS Backup refuses an
  unversioned bucket.** The `ExpireOldVersions` lifecycle rule deletes a
  replaced version after a day, and a delete marker once nothing is left
  behind it. It is unconditional: a no-op on an unversioned bucket, and after
  backup is turned off it still clears what versioning left. (S3 can only
  suspend versioning, and CloudFormation does not say what removing
  `VersioningConfiguration` does, so the rule is what keeps the cost bounded
  either way.) A short window also keeps backups small: each one stores every
  version in the bucket when it runs, and AWS Backup bills each object and
  each delete marker as at least 128 KB.
- **The vault and `AWSBackupRole` are both `Retain`.** A stack delete, or
  setting `BackupSchedule` back to `none`, leaves the backups to expire on
  their own dates. AWS Backup will not delete a vault holding backups. And a
  backup whose role is gone can no longer expire: it lingers, billed, as
  `EXPIRED`. Like the retained data buckets, a retained vault blocks creating
  a new stack of the same name with backup on.
- **`AWSBackup` stays in the role's logical id**, and so in its generated
  name. AWS Backup's managed user policies let people pass only roles whose
  names contain it, and this is the role a person picks to restore.
- **ACLs and object tags are left out of the backups.** Both default to on.
  The bucket has ACLs turned off (bucket owner enforced), and a restore of a
  backup carrying ACLs into a bucket like that fails. Nothing here tags
  objects.
- **The selection names the bucket by ARN**, so AWS Backup's per-region
  service opt-in does not apply. Opt-in filters only tag-based selections.
- **A restore never overwrites.** It skips every key the destination already
  has, so it brings back deleted files but not overwritten ones. Undoing
  damage means restoring into a scratch bucket and syncing back.
- **The alert is an EventBridge rule scoped to the vault's name**
  (`detail.backupVaultName`), on `FAILED`, `ABORTED`, `EXPIRED` and
  `PARTIAL`, publishing the raw event to an SNS email subscription. It matters
  because backups expire whether or not newer ones succeed: a deleted bucket
  nobody noticed would have nothing left to restore `BackupRetentionDays`
  later.
- Continuous backup (point-in-time) was not chosen: a restore to the day is
  enough, and periodic snapshots are simpler. Cross-account and cross-region
  copies were left out, because an instance may have one account. An
  institution that wants them can add them outside the stack.
- **A restore brings back objects, never the bucket's settings.** If the
  bucket itself is deleted, it has to be made again by hand, with the same
  name, versioning, `IIIFBucketPolicy` and the lifecycle rules, before
  restoring into it. CloudFormation's drift-aware
  change sets (`--deployment-mode REVERT_DRIFT`) can recreate a deleted
  bucket, but not its `AWS::S3::BucketPolicy`, which has no drift detection,
  and a raw change set must name every parameter's previous value or reset
  it.

> **Checked on staging, 2026-12-04**, after its first nightly backup: a
> whole-bucket restore into a versioned scratch bucket matched the live
> bucket's object count and bytes (1,610 objects), and kept Content-Type and
> a TIFF's `width`/`height`/`pages` metadata. Staging has no A/V, so
> `media.json`'s `no-cache` is untested. The console's Default role failed
> with access denied; the stack's `AWSBackupRole` worked.

## Project Structure
```
app/
  aws/
    template.yml          # SAM template — all infra (S3, Cognito, API Gateway, Lambdas, CloudFront, the admin UI)
    deploy-role.yml       # the role this repo's workflows assume; its own stack, deployed by hand per account
    release-bucket.yml    # one region's release bucket; its own stack, deployed by hand (RELEASING.md)
    branding/             # the product's default branding: none (an instance brings its own)
    lambdas/
      iiif-image/          # Lambda: converts source images to pyramid TIFFs (Level 2)
      manifest/            # Lambda: the whole API — works, collections, users, publish routes
        store.js           #   the ONE manifest writer: S3 PUT, then refresh its collection entry
        collectionStore.js #   collection documents: versioned reads, conditional writes, reconcile
        publishRoutes.js   #   start a run, read its progress, flip the alias
        importRoutes.js    #   collection import: preview, start a run, read its progress
      public-search/       # Lambda: GET /search/{slug}, the one unauthenticated route
      publish/             # Lambda: PublishStateMachine's task worker
      import/              # Lambda: ImportStateMachine's task worker
      av-transcode/        # Lambda: submits MediaConvert jobs, records their outcome
      instance-setup/      # Lambda: the InstanceSetup custom resource (UI, branding, config.json, first admin)
  shared/                  # SDK-free unless noted; see Testing Guidelines
    space.js               # working/published spaces and their key + URL prefixes
    collection.js          # IIIF Collection documents, slugs, partOf, reconciliation
    publish.js             # the URL-rewriting transform, content hashes, the run plan
    search.js              # published index/alias names and the document shape
    worksList.js           # the works list and its status column, from two leaves
    access.js              # every authorization decision
    language.js            # IIIF language maps
    sourceFetch.js         # fetching someone else's IIIF doc, and dropping A/V
    av.js                  # A/V key layout, MediaConvert job settings, media.json
    hls.js                 # HLS playlists: every reference, what to refuse, rewriting
    avImport.js            # which imported A/V canvases we can host, and why not
    avCopy.js              # copy one A/V canvas's stream into av/ — loads the SDK
    imageRequest.js        # Image API sizes made safe for our v3 server
    manifest.js            # manifest keys/templates/listing — loads the SDK
    opensearch.js          # signed HTTP to the domain — loads the SDK
    assetCopy.js           # copy one canvas's image onto our Image API — loads the SDK
    instanceSetup.js       # what InstanceSetup writes to the UI bucket, and how
ui/                        # Next.js frontend, a static export (out/)
  src/app/                 #   routes: one folder per route, layouts, not-found
  src/screens/             #   the screen each route renders
  src/lib/config.js        #   /config.json, the instance's settings, read at run time
  src/lib/branding.js      #   the branding slots
  src/lib/routes.js        #   every address that names a collection or a work
  scripts/config.mjs       #   npm run config: point the dev server at a deployed stack
  next.config.mjs
instance-template/         # an instance repo's starting point (to be nulib-ds/understory-instance)
scripts/
  build.sh                 # the UI's export into ui/.layer/, then sam build --use-container
  release.py               # publish a built Understory as a release (RELEASING.md)
.github/workflows/
  deploy.yml               # deploys staging-understory on push to staging (see Deploying)
  release.yml              # publishes a release on push to main
RELEASING.md               # what a release is, semver rules, the contract
CHANGELOG.md               # one section per release, its GitHub Release notes
samconfig.yaml.example     # copy to samconfig.<you>.yaml for your dev stack (see Deploying)
samconfig.staging.yaml     # staging-understory's config, tracked (no account identifiers in it); yours is gitignored
```

> Note: `app/storage/`, if present, is a vestige of an earlier approach and is not used by any current Lambda.

## Build, Test, and Development Commands
- `npm install` — install root dependencies; run inside `ui/` and any Lambda subdirectory separately.
- `npm test` — every pure test under `app/**/__tests__/`, with Node's runner.
- `scripts/build.sh` — everything a deploy needs, from source: the admin UI's static export, copied to `ui/.layer/understory-ui/` where `UiLayer` expects it, then `sam build --use-container`. Docker must be running; `--use-container` is required so SAM installs native dependencies (e.g. sharp) inside a Linux arm64 container matching the Lambda runtime.
- `cd app/aws && sam deploy --config-file ../../samconfig.<you>.yaml` — deploy your personal dev stack after `scripts/build.sh` (see **Deploying**).
- `cd app/aws && sam sync --watch --config-file ../../samconfig.<you>.yaml` — fast iterative redeploys of Lambda code changes to your personal stack (see Local Development).
- `scripts/release.py` — publish a built Understory as a release (see `RELEASING.md`).

> **Never run a bare `sam build` as a substitute when Docker is down.** It builds *every*
> function, and `iiif-image` bundles `sharp`'s platform-specific native binary. Off a Mac
> you get `@img/sharp-darwin-arm64` instead of `linux-arm64`, the build and deploy both
> report success, and the converter then dies on cold start with
> `Could not load the "sharp" module using the linux-arm64 runtime`. Nothing surfaces in
> the UI except imports that stall on "Converting image…", because the pyramid TIFF never
> appears. Start Docker and rebuild with `--use-container` instead. To confirm a build is
> sound: `ls app/aws/.aws-sam/build/IIIFImageFunction/node_modules/@img/` should list
> `sharp-linux-arm64` and no `darwin` entries.
- `cd ui && npm run dev` — start the Next.js dev server (port 3000) for the frontend, pointed at a deployed stack by `npm run config -- <stack>` (see Local Development). `npm run build` is the static export `scripts/build.sh` ships.

## Deploying

There are three kinds of stack, and two ways to deploy one:

| Stack | Runs | Deployed by | Config |
|---|---|---|---|
| `<you>-dev-understory` | your working tree | you: `scripts/build.sh`, then `sam deploy` | `samconfig.<you>.yaml`, on your machine; start from `samconfig.yaml.example` |
| `staging-understory` | the `staging` branch | `.github/workflows/deploy.yml`, on every push to `staging` | `samconfig.staging.yaml`, tracked at the repo root |
| An instance: NU's `understory-digital-scholarship`, or another institution's | a published release | its own instance repo: `scripts/upgrade`, then `sam deploy` | `samconfig.yaml` in that repo |

Branches flow **feature branch → `staging` → `main`**. Pull requests from a
feature branch target `staging`, and merging one deploys it to staging.
Merging `staging` into `main` publishes a release (`.github/workflows/release.yml`,
`RELEASING.md`) and deploys nothing. Only dev and staging stacks run
unreleased code. Every instance, NU's production included, runs exactly the
release named by the `understory.yml` in its repo.

A stack's UI and backend always move together: the UI is part of the stack
(see **The admin UI**), so one `sam deploy` ships both, and a deploy that
rolls back rolls the UI back too.

### From source: dev and staging

```
scripts/build.sh
cd app/aws
sam deploy --config-file ../../samconfig.<you>.yaml
```

Deploy staging by hand only to create it the first time, and then from a clean
checkout of `staging`, so that what runs is what is merged.

A relative `--config-file` resolves against the template's directory
(`app/aws`), whatever directory you run from and whether or not a build has run,
hence the `../../`.

**The configs live at the root, not in `app/aws`, because of the container
build.** Every function but `iiif-image` has `CodeUri: ../`, all of `app/`, and
the build mounts only that directory in the container and copies everything
under it. A symlink in `app/aws` points at a file the container cannot see, and
the build fails with `CopySource - [Errno 2] No such file or directory`.
`--mount-symlinks` does not help: it mounts only symlinks at the top of `app/`.
The same applies to anything a CI job checks out.

What each kind of config looks like:

- **A dev config puts everything under `global`**, as the example does.
  `sam sync` reads only its own section and `global`, never `deploy`, so this is
  what lets `sam sync --watch` find the stack.
- **A shared config puts everything under `deploy`.** `sam sync` then has no
  stack name and refuses, which is the point: it skips changesets, and AWS
  advises against it outside development.

  ```yaml
  version: 1.0
  default:
    deploy:
      parameters:
        stack_name: staging-understory
        s3_prefix: staging-understory
        region: us-east-1
        resolve_s3: true
        confirm_changeset: true
        capabilities:
          - CAPABILITY_IAM
          - CAPABILITY_AUTO_EXPAND
        tags:
          - Project=understory
        parameter_overrides:
          - AdminEmail=""
          - InstitutionName="Northwestern University Libraries"
          - AccentColor=purple
          - BaseDomainName=<base>
          # CertificateArn and HostedZoneId are left out on purpose: see
          # "No tracked config names an AWS account" below.
  ```

Things that will bite:

- **There is no shared base file.** SAM reads exactly one config per command
  and files do not inherit. A template `Default` does not fill that gap after
  the first deploy: it reaches a stack only when the stack is created (see the
  point about deleted lines below). A value every stack must change together
  is either named in each config or should not be a parameter at all, which is
  why serverless-iiif's version is a literal in the template: a release pins it.
- **Keep no `samconfig.toml` or `samconfig.yaml` in `app/aws`.** Without
  `--config-file`, SAM falls back to those two there, the TOML winning if both exist.
  With neither present, a forgotten flag fails for want of a stack name rather
  than deploying whatever stack the fallback names. Both stay in `.gitignore`,
  because `sam deploy --guided` with no config creates `samconfig.toml` and
  writes its answers into it. (`instance-template/samconfig.yaml` is the one
  exception: an instance repo commits its config.)
- **Never `sam deploy --guided` against a tracked config.** It writes its
  answers back into the file, reformatted.
- **No tracked config names an AWS account.** Nothing in them is a credential,
  but account identifiers stay out of this public repo: `samconfig.staging.yaml`
  leaves out `CertificateArn` (its ARN carries the account id) and
  `HostedZoneId`, and the stack keeps the values it was created with (see the
  next point). Changing one means a hand deploy whose `--parameter-overrides`
  names every parameter, because a command-line override replaces the file's
  list instead of adding to it. A real secret, if a parameter ever needs one,
  comes from a GitHub secret, never a file.
- **Deleting a line from `parameter_overrides` changes nothing on an existing
  stack.** For every parameter the config does not name, `sam deploy` asks
  CloudFormation for `UsePreviousValue`, so the stack keeps whatever it was last
  given. Only a new stack falls back to the template's `Default`. To clear a
  value, write it empty, which is `Key=""` (SAM refuses a bare `Key=`). So name
  every parameter a stack uses, empty ones included, and the config is the
  whole truth about the stack.
- **A config may name only parameters the template declares.** CloudFormation
  refuses an override for any other, so removing a parameter from the template
  breaks every config that still names it. That is why removing one is a major
  release (`RELEASING.md`).

### From a release: instances

> **Every instance's code comes from one place: the release buckets,
> `understory-releases-<region>`, in NU's staging account (stack
> `understory-releases`, `app/aws/release-bucket.yml`).** Instances read them
> on every create, update and rollback, so nothing in them is ever deleted or
> overwritten, and there is no second copy anywhere. Read "The release
> buckets" in `RELEASING.md` before changing anything about them.

An instance is a stack plus a repo of its own, made from the template repo
`nulib-ds/understory-template` (**Use this template**). That repo is
`instance-template/` as of the latest release, with its `understory.yml`,
republished by `release.yml` on every release and never edited by hand (see
"The template repo" in `RELEASING.md`). The instance repo holds no source code:

| File | What it is |
|---|---|
| `samconfig.yaml` | The stack's name, region and every parameter. Committed: it is the instance. |
| `understory.yml` | The packaged template of one release, copied in by `scripts/upgrade <version>` and checked against its published checksum by `scripts/verify` before every deploy. Never edited. |
| `branding/` | The instance's look (see **The admin UI**). |
| `.github/workflows/deploy.yml`, `github-deploy-role.yml` | Optional: deploy on every push to `main`, through an OIDC role in the instance's account. |

`sam deploy` in that folder is the whole deploy. Nothing is built, so it needs
the SAM CLI and AWS credentials, and no Docker, Node or GitHub token. Every
function's code in `understory.yml` is already an S3 object in the release
bucket, which Lambda copies into each function as CloudFormation creates or
updates it; a running instance never reads the bucket. The one local path left is `BrandingLayer`'s `ContentUri: branding/`,
which `sam deploy` zips and uploads itself, so an instance's branding ships
through CloudFormation like any other change: in the change set, and rolled
back with it.

An upgrade is a pull request that replaces `understory.yml`, so its diff is
exactly the infrastructure that will change. A wrapper template nesting the
release was considered and rejected: a nested stack gets a generated name with
uppercase letters and a random suffix, and every resource here is named after
its stack, which S3 and OpenSearch refuse; and the wrapper would have to repeat
every parameter, so each minor release would mean editing it.

> **Seen working on 2026-11-17**, before the real release bucket existed, with
> a throwaway bucket and instance in the staging account (both deleted since,
> so `understory-releases-*` stays the one source): `scripts/release.py`
> published `1.0.0-rc.1`, and a copy of `instance-template/` took it with
> `scripts/upgrade` and `scripts/verify`. `verify` refused an edited
> `understory.yml`. A plain `sam deploy` from that folder, with no build, then
> created the instance: it reported `1.0.0-rc.1`, served the folder's branding
> at `/branding/` with the right content types (its README left out), and its
> sign-in screen showed the instance's palette and `sign-in.html`.

### The admin UI

Every stack hosts its own admin UI: the static export of `ui/` in `UiBucket`,
served by `AdminDistribution` at the `AdminUrl` output
(`admin-<project>.<base>` with a custom domain, the distribution's
`*.cloudfront.net` name otherwise). Amplify Hosting is gone, and with it the
GitHub token, the hosted-UI branch and the separate UI build.

- **One build serves every instance.** Nothing about a stack is compiled in:
  the UI reads `/config.json` at run time (see **Environment**), so the same
  release works for every instance.
- **`InstanceSetup` does the rest** (`Custom::InstanceSetup`,
  `app/aws/lambdas/instance-setup/`, decisions in `app/shared/instanceSetup.js`).
  On every create and update it copies `UiLayer` (the UI, at
  `/opt/understory-ui`) and `BrandingLayer` (the rest of `/opt`) into
  `UiBucket`, writes `/config.json`, deletes everything else there,
  invalidates `/*`, and invites `AdminEmail` if no such user exists. On delete
  it empties `UiBucket` and never deletes a user.
- **It re-runs whenever a layer changes.** SAM versions layers by content, so
  a new UI build or a branding edit is a new layer ARN, which is a property
  change. Its `PhysicalResourceId` is fixed, so an update is never mistaken for
  a replacement, whose Delete would empty the bucket.
- **Content types are set explicitly**, because the distribution sends the
  managed `SecurityHeadersPolicy`, nosniff included: a `theme.css` served as
  `application/octet-stream` would never apply. HTML, `config.json` and
  branding are `no-cache`; `_next/static/*` is immutable.
- **`AdminRouterFunction`** does the routing a server used to: `/users` is
  `users.html`, and the old path-shaped links (`/collection/{slug}`,
  `…/work/{id}`, `…/search`, `/collections`) redirect to their query-string
  equivalents (see **UI Structure**). A slug there matches only the slug
  pattern, so the export's own files pass through: Next.js fetches
  `/collection/work.txt` on every in-app move to a work, and 1.0.0, which
  matched any segment, redirected it to `/collection?slug=work.txt`. Every
  redirect carries `cache-control: max-age=86400`: a 301 without it is kept
  by the browser indefinitely, and 1.0.0's wrong ones stayed in each browser
  that saw them until its cache was cleared. Its cases are in
  `app/aws/__tests__/adminRouter.test.js`.
- **Branding** is the instance's `branding/` folder, published at `/branding/`:
  `theme.css` (loaded last), `header.html`, `footer.html`, `sign-in.html` and
  a favicon. Snippets are rendered by `renderSnippetHtml`
  (`ui/src/lib/iiifHtml.js`) from the IIIF HTML whitelist plus a few layout
  tags and `class`, never with `innerHTML`, so a snippet cannot run script.
  The slots and the documented CSS tokens are part of each release's contract
  (`RELEASING.md`). A stack deployed from source gets `app/aws/branding/`,
  which is empty: the top bar shows `InstitutionName` in `AccentColor`.
  Northwestern's palette and wordmark are NU's own branding, in NU's instance
  repo, not the product's.

> **Seen working on `mat-dev-understory`, 2026-11-17.** The update from the
> Amplify template replaced no stateful resource (both buckets, the user pool
> and the search policy were plain Modifies) and deleted the Amplify app.
> `InstanceSetup` wrote the UI and `config.json`, every route and redirect
> answered as above, and the sign-in showcase loaded through
> `IIIFDistribution`.

### Deploying from GitHub Actions

Two workflows, both following `nulib/dc-api-v2`'s deploy workflow:

- **`deploy.yml`**, on every push to `staging` (changes to Markdown and
  `docs/` alone are skipped) and on demand. In the GitHub environment
  `staging`, it runs `npm test`, assumes `understory-github-actions-staging`,
  runs `scripts/build.sh` and then `sam deploy` with the tracked
  `samconfig.staging.yaml`.
- **`release.yml`**, on every push to `main`. In the GitHub environment
  `release`, it checks that `package.json`'s version has no tag yet and has a
  `CHANGELOG.md` section, runs `npm test`, assumes
  `understory-github-actions-release` in the account that owns the release
  buckets, runs `scripts/build.sh` and `scripts/release.py`, then tags the
  version and creates its GitHub Release. It deploys nothing.

Runs queue and are never cancelled. Cancelling the runner would leave
CloudFormation running, and the next run would fail against a stack still
`UPDATE_IN_PROGRESS`.

What has to exist outside this repo:

| Where | What |
|---|---|
| GitHub environment `staging` | A deployment-branch rule allowing only `staging`. Secret `AWSACCOUNT` (the account id). |
| GitHub environment `release` | A deployment-branch rule allowing only `main`. Secret `AWSACCOUNT`: NU's staging account, where the release buckets live. Repository variable `RELEASE_REGIONS` (space-separated; default `us-east-1`). |
| The staging account | Both roles, `understory-github-actions-staging` (an administrator) and `understory-github-actions-release` (the release buckets only): stacks of the same names, deployed by hand from `app/aws/deploy-role.yml` (the command is at its top) |
| The staging account, per region | The release bucket `understory-releases-<region>`: stack `understory-releases`, from `app/aws/release-bucket.yml` (see `RELEASING.md`) |

Things that will bite:

- **The role is its own stack, never part of `template.yml`.** IAM evaluates a
  role's policy on every request. If the workflow's role were in the stack it
  deploys, a deploy that changed the role could cut itself off part-way, and
  only a hand deploy could recover it. Deleting the app stack would also delete
  CI's way in. Nothing the workflow deploys can touch it as a separate stack.
- **It is not nulib's `github-actions-role`.** `nulib/infrastructure` creates
  that role's trust entries as `repo:nulib/<repo>:*`, which cannot name another
  org. The GitHub OIDC provider it trusts is the one that Terraform created in
  each account. `deploy-role.yml` references it by its fixed ARN and never
  creates one: an account holds only one provider per URL.
- **The repo uses GitHub's immutable OIDC subjects**, which carry the owner and
  repo ids: `repo:nulib-ds@79535802/understory@1191898493:environment:<env>`. A
  trust entry written like nulib's, `repo:nulib-ds/understory:*`, never matches,
  and the run fails at assume-role. The trust is an exact match on that subject
  and on the `sts.amazonaws.com` audience, with no wildcard, because the role is
  `AdministratorAccess` and the repo is public.
- **Sessions last two hours** (`MaxSessionDuration` on the role, and
  `role-duration-seconds` in the workflow). A deploy waiting on CloudFront or
  OpenSearch can outlast the default hour, and `sam deploy` then fails while
  CloudFormation carries on.
- **The Actions logs are public, like the repo.** The deploy prints the
  config's overrides, which is fine because the config is public too; the
  account id comes from the `AWSACCOUNT` secret, which GitHub masks. Nothing
  else that should stay private may ever be read from a file into a log:
  GitHub masks only the secrets it stores.
- **No workflow pastes `${{ }}` into a `run` script.** Values reach the shell
  through `env`. `release.yml` reads the version from `package.json`, a file
  any merged commit can change, and checks it is semver before using it.
- **The workflow does not create a shared stack.** Do the first create by hand,
  so the change set can be reviewed, and let the workflow deploy every change
  after that.
- **The runner is `ubuntu-24.04-arm`**, the Lambdas' own architecture, so the
  container build needs no emulation. It is free for a public repo.

> **First run on `staging`, 2026-10-07**, from the merge that added the
> workflow, back when the config came from the private `nulib/tfvars` repo.
> The role's trust and `sam deploy` worked, and the public log held no token
> and no account id. The tracked config has not been through a run yet.
>
> **`release.yml` published 1.0.0 on 2026-11-17**, on its third run. The
> first stopped at `sam build`, because the release role could not read
> serverless-iiif's template (#29), and the second at publishing, because
> `scripts/release.py` was not executable (#30). Neither published anything,
> so 1.0.0 was still unused. The GitHub Release carries no files.
>
> **The release role was checked with IAM's policy simulator, 2026-11-17.**
> Allowed: get and put objects under `v*/`, and list, in this account's
> `understory-releases-*` buckets; and reading serverless-iiif's template from
> the Serverless Application Repository, which `sam build` needs for
> `IiifServer` (the first release run failed without it). Denied: deleting an
> object, writing outside `v*/`, a same-named bucket in another account, the
> staging stack's data bucket, reading any other SAR application, publishing
> one, and any CloudFormation, Lambda or IAM action.

### Moving NU's stacks

Production's two buckets were backed up first (2026-11-17).

1. **Staging: done, 2026-11-17.** Its config is the tracked
   `samconfig.staging.yaml`, and `deploy.yml` no longer reads `nulib/tfvars`.
   Amplify's domain held `admin-understory.<base>`, which CloudFront will not
   give a second distribution, so staging's old template was deployed first
   with `GitHubBranch=""`. That deleted the Amplify app, and Amplify removed
   its own DNS record with it. The admin UI was down until the new version
   deployed; the IIIF documents, images and search stayed up. The
   `TFVARS_DEPLOY_KEY` secret on the `staging` environment, and its deploy key
   on `nulib/tfvars`, are no longer used.
2. **Releases: done, 2026-11-17.** 1.0.0 is in `understory-releases-us-east-1`,
   private, and readable by the production account (`ReaderAccountIds`).
   `Public=true` waits until releases are shared beyond NU.
3. **NU's instance: live, 2026-11-19.** `understory-digital-scholarship`,
   from the public repo `nulib-ds/understory-digital-scholarship`, runs v1.0.1
   in the production account, and has taken over production's three hostnames,
   so the restored documents needed no rewriting and every Canopy site's links
   still work. Its `RUNBOOK.md` records the procedure as run. In short:
   - the stack was created without a domain;
   - the backup's IIIF bucket was restored into it, and its source bucket was
     not: the originals are not kept (see the lifecycle item below);
   - production's domain was cleared in place, through a reviewed change set,
     and the new stack deployed with it;
   - each collection was republished to rebuild search, and its users invited
     again.

   `production-understory` still exists, with no hostnames and no editors,
   until it is retired.
4. **Branches.** `mat-dev` is deleted, and `kdid-dev` too (2026-11-19), once
   kdid's dev stack had dropped Amplify.

#### What's left, and who picks it up

As of 2026-11-19. Tick items off here as they land, so this stays the one list.

- [x] **kdid: the production cutover.** Done 2026-11-19, following
  `RUNBOOK.md` in `nulib-ds/understory-digital-scholarship`, on v1.0.1. All
  three untried pieces worked: Lambda in the production account read its code
  from the release bucket in the staging account; serverless-iiif's nested
  stack deployed under the 30-character stack name; and clearing production's
  domain in place freed the names for the new stack.
- [ ] **kdid: retire `production-understory`.** When the new instance has run
  for a while: `aws cloudformation delete-stack --stack-name
  production-understory`, in the production account (runbook, step 8). Its two
  data buckets are kept. Its source bucket and the backup are then the only
  copies of the originals, so delete those deliberately, if ever.
- [x] **kdid: move `kdid-dev-understory` off Amplify.** Done 2026-11-19. In
  `samconfig.kdid.yaml`, remove `GitHubRepo`, `GitHubBranch`,
  `GitHubOAuthToken`, `UIAutoBuild`, `ImageApiForceHost` and
  `ServerlessIiifVersion`, and add `AdminEmail`, `InstitutionName` and
  `AccentColor` (see `samconfig.yaml.example`). Then `scripts/build.sh` and
  `sam deploy`. The stack has no custom domain, so it updates in one deploy.
  Then delete the `kdid-dev` branch.
- [ ] **Mat: check staging signed in.** A work page, an upload and Invite, at
  `admin-understory.rdc-staging.library.northwestern.edu`. Everything else on
  staging is checked.
- [ ] **After the cutover: remove what nothing uses.**
  - `TFVARS_DEPLOY_KEY` on the `staging` and `production` environments, and
    its deploy key on `nulib/tfvars`;
  - the `production` environment itself;
  - the `understory-github-actions-production` role stack;
  - `understory/` in `nulib/tfvars`.
- [x] **The next release, 1.0.1.** Done 2026-11-19, merged with a merge
  commit. The template job ran on its own, and `nulib-ds/understory-template`
  reads "Understory v1.0.1."
- [ ] **Later: share releases beyond NU.** Add a LICENSE, then deploy the
  `understory-releases` stack with `Public=true`.
- [ ] **Later: expire originals in the source bucket.** NU keeps no originals
  (a presentation system, not a preservation one), so a lifecycle rule on
  `SourceBucket` belongs in the template, in a release. Decide how long an
  original lives: past its conversion, and past an A/V transcode. And decide
  what an unattached A/V upload's expiry means: the work's recovery list reads
  the source bucket, so it drops off.
- [ ] **kdid: back up production's IIIF bucket.** Once a release carries
  **Backup** (above): in the instance repo, `scripts/upgrade` to it, set
  `BackupSchedule=daily` and `BackupRetentionDays=30`, deploy, check the next
  day's recovery point, and try one restore into a scratch bucket (instance
  README, "Backups").

### Tags come from the config, not the template

`tags` in a stack's config (`Project=understory` in the example and the shared
configs) become stack tags, and CloudFormation copies stack tags onto every
resource in the stack that takes them, the nested serverless-iiif stack
included. The template declares no `Tags` anywhere. Doing it there would mean an
`!If` on each of some forty resources so that a fork could switch them off; this
way a fork drops the line, or names its own.

- **Unlike a parameter, deleting the `tags` line removes the tags.** With none
  given, SAM sends CloudFormation an explicit empty tag list (`Tags=`), which
  clears the stack's tags on the next deploy. The config is the whole truth
  about tags without any extra effort.
- **A dev config keeps `tags` under `global`**, with everything else.
  `sam sync` deploys infrastructure changes with tags too, so a `sam sync` that
  could not see them would strip them.
- **Adding tags to a running stack replaces nothing.** This was checked with an
  unexecuted change set on `kdid-dev-understory` (2026-10-06). Every resource
  showed as a Modify whose only real change was its tags. The `Conditional`
  replacements it listed (two `Lambda::Permission`s, and an Amplify branch
  since removed) happen only if an ARN changes, and adding a tag changes none.
  `SearchCollection`'s schema makes its tags create-only, but the change set
  still treats stack tags there as a plain Modify.
- **Not tagged:** anything created at run time rather than by CloudFormation.
  That covers Lambda's own log groups (the template declares none) and
  MediaConvert jobs. It also misses SAM's artifact bucket (`resolve_s3`), which
  belongs to the account-wide `aws-sam-cli-managed-default` stack.

## Local Development

Every developer deploys and works against their **own personal SAM stack** rather than a shared one — there is no local emulation of Cognito/S3/API Gateway. "Local" means: the UI dev server runs on your machine, talking to real AWS resources.

### Prerequisites
- Docker running (needed for `sam build --use-container`).
- Node/npm installed.
- An AWS SSO profile with access to the target account (ask a teammate which profile/account this project deploys to if you don't know — check `~/.aws/config` for candidates). This repo has been deployed under an `AWSAdministratorAccess`-type profile.

### 1. Authenticate to AWS
```
export AWS_PROFILE=<your-profile>   # e.g. staging-admin
aws sso login
aws sts get-caller-identity         # sanity check — should return your account/role, not an error
```
SSO sessions expire; re-run `aws sso login` whenever `sam`/`aws` commands start failing with `ExpiredToken`/`ExpiredTokenException`.

### 2. Stand up (or update) your personal stack
1. Copy `samconfig.yaml.example` at the repo root to `samconfig.<you>.yaml` beside it (gitignored; see **Deploying** for why not in `app/aws`) and set `stack_name` and `s3_prefix` to something unique to you, e.g. `<yourname>-dev-understory` (see Naming). Set `AdminEmail` to your address to be invited as the stack's first admin.
2. Build and deploy:
   ```
   scripts/build.sh
   cd app/aws
   sam deploy --config-file ../../samconfig.<you>.yaml
   ```
   Every parameter has a default, so there is nothing to answer and no need for `--guided`. The stack hosts its own UI at the `AdminUrl` output.
3. On later changes, the same commands. Add `--no-confirm-changeset` to skip the interactive `y/N` prompt if you've already reviewed the changeset shape.
4. For fast iteration on Lambda code without a full deploy, use `sam sync --watch --config-file ../../samconfig.<you>.yaml` (or `sam sync --code` with the same flag for a one-shot sync) instead.
   - **Caveat:** `IiifServer`, the nested `AWS::Serverless::Application` wrapping `samvera/serverless-iiif`, does not hot-sync via `sam sync --watch` the way the top-level `ManifestFunction`/`IIIFImageFunction` do. Changes affecting it need a full `sam deploy`. This is a third-party component that rarely changes, so it's a minor caveat in practice.
   - `sam sync` does not rebuild the UI. For UI work, use the dev server (below); `scripts/build.sh` and a deploy put a new UI on the stack.

### 3. Point the UI at your stack
```
cd ui
npm run config -- <your-stack-name> --profile <your-profile>
```
This reads the stack's `AdminUrl` output and copies its `/config.json` and branding files into `ui/public/` (both gitignored), where the dev server serves them at the paths the deployed UI reads. Run it again after a deploy that changes either.

### 4. Run the UI and sign in
```
cd ui
npm run dev
```
Open `http://localhost:3000`. You'll land on the sign-in screen — this is expected, the whole app is behind auth. With `AdminEmail` set, Cognito has emailed you a temporary password. Without it, create a user by hand (the pool uses email as the username):
```
aws cognito-idp admin-create-user \
  --user-pool-id <userPoolId from config.json> \
  --username <your-email> \
  --user-attributes Name=email,Value=<your-email> Name=email_verified,Value=true \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password \
  --user-pool-id <userPoolId from config.json> \
  --username <your-email> \
  --password '<a-password-meeting-the-pool-policy>' \
  --permanent
```
(If `admin-create-user` says the user already exists, just run the `admin-set-user-password` step to reset it.) Add yourself to the `admin` group (see **Bootstrapping** under Roles and permissions), then sign in: you land on **Collections**. Once you are an admin, invite everyone else from the Users screen.

## Environment

### The UI's runtime config (`/config.json`)
The UI reads every setting at run time from `/config.json`
(`ui/src/lib/config.js`), so one build serves every instance. `AuthGate` loads
it, configures Amplify (`initializeApi`, `ui/src/lib/api.js`) and loads the
branding before anything renders. `InstanceSetup` writes it from the stack;
`npm run config` copies a deployed one for local work. Nothing in `ui/` reads
`process.env`.

| Key | What it is |
|---|---|
| `version` | The release, `0.0.0-dev` from source (`UnderstoryVersion`). |
| `region` | The stack's region. |
| `apiUrl` | `ManifestHttpApi`'s root; `/manifests`, `/collections` and `/users` hang off it. |
| `documentsUrl` | `IIIF_BASE_URL`: the IIIF documents host. |
| `imageApiUrl` | `IMAGE_API_BASE_URL`: the Image API base, ending `/iiif/3`. |
| `iiifBucket`, `sourceBucket` | The IIIF output bucket (Amplify's default Storage bucket) and the source bucket uploads go to. |
| `userPoolId`, `userPoolClientId`, `identityPoolId` | Cognito, for `AuthGate` and the sign-in screen. |
| `institutionName`, `accentColor` | The `InstitutionName` and `AccentColor` parameters. |
| `brandingFiles` | The paths under `/branding/` the deploy found, which the UI loads from. |

## Naming

The project is **Understory** everywhere: the UI, the repo
(`https://github.com/nulib-ds/understory`), the packages and the AWS footprint.

| | Shape | Example |
|---|---|---|
| Personal dev stack | `<owner>-dev-understory` | `mat-dev-understory` |
| Shared environment | `<env>-understory` | `staging-understory` |
| Instance | its instance repo's name | `understory-digital-scholarship` (`SearchCollectionName=understory-ds`) |
| Packages | `understory`, `understory-<part>` | `understory-ui`, `understory-manifest` |

Every AWS name derives from the stack name — the buckets (`<stack>-iiif`,
`<stack>-source`), Lambdas, state machines, Cognito pool, the UI and branding
layers (`<stack>-ui`, `<stack>-branding`), search collection and search-index
prefix — so `stack_name` in
a stack's SAM config is the whole of a stack's identity, and changing it means a new
stack. A name longer than 27 characters also needs `SearchCollectionName`,
because Serverless caps the search collection's and its policies' names (see
**Search index**). The one
exception is the custom-domain hostnames, built from `ProjectName`
(`understory`) and `BaseDomainName`: only one stack per base domain can hold
them, which is why a dev stack leaves `BaseDomainName` empty. Staging shares an
account with the dev stacks; the environment segment is what keeps the names
apart.

A bare `iiif` names the standard, not the project, and stays: the `-iiif` bucket
suffix, `iiif-image`, `IIIFDistribution`, `IIIF_BASE_URL`, `/iiif/3`.

The extension terms written into documents — `MANAGED_KEY`, `ITEM_COUNT_KEY`,
`CONTENT_HASH_KEY`, `LANGUAGES_KEY` — all hang off `EXTENSION_NAMESPACE` in
`app/shared/collection.js`, `https://nulib-ds.github.io/understory/ns#`. It is
an identifier and need not resolve. Changing it changes the stored data format,
so do it only while the data is disposable.

## Sign-in showcase

The sign-in screen renders before anyone is authenticated, and every HttpApi
route sits behind `DefaultAuthorizer: CognitoAuthorizer` — so it cannot call the
API at all. It reads `working/showcase.json`, a small public object the backend
writes into the IIIF bucket, through `IIIFDistribution` (`documentsUrl` in
`/config.json`), and picks five of the pool at random per visit. Until
2026-11 it read the bucket directly, which the bucket has refused since it
went behind CloudFront, so the sign-in screen showed no images.

Deliberately a static object rather than an unauthenticated `/showcase` route:
it keeps every API route behind Cognito, and bounds what an anonymous visitor
can see to a fixed sample instead of handing them a way to enumerate the corpus.
The images themselves are already publicly served by the Image API, but note
that the file does expose a sample of work identifiers to anyone who loads the
sign-in page — that is inherent to showing real works there.

It lives at `working/showcase.json` — inside a space, because the bucket policy
only serves those two prefixes anonymously and this file is read before anyone
can call the API. It is refreshed by `POST /collections/reindex`
(`refreshShowcase`), which has already paid for the corpus read, using
read-compare-write so an unchanged corpus writes nothing. It used to ride on
`GET /manifests`, which no longer exists. Tiles are requested as
`square/^400,400` (written `%5E`) so every one is an identical square regardless
of the source aspect ratio. The `^` matters on Image API 3: the pool can include
A/V posters, and a 320×240 poster's square is only 240px, which v3 refuses to
serve at 400 without it. See **Image API version** under CDN.

## Asset list performance

A work can have hundreds of canvases (one here has 271), and the asset list is a
dnd-kit sortable. Three things keep dragging usable, and it is worth knowing
which problem each one solves — they are not interchangeable:

**Only `CANVAS_WINDOW_STEP` (40) cards are mounted at a time**, extended as a
sentinel below the list scrolls into view. This is the one that matters for drag
lag: dnd-kit measures the rect of *every mounted sortable* when a drag starts,
and that cost is linear in the count — measured at roughly 1.9ms each, so 271
cards stalled the first frame of a drag for over half a second (2 cards: 42ms,
271 cards: 540ms, 40 cards: ~200ms). **The trade-off is deliberate: you can only
reorder among rendered cards.** `handleDragEnd` looks indices up in the full
`canvasIds`, and the window is a prefix slice, so indices stay absolute and
correct. The observer is attached with a *callback ref*, not `useEffect` —
`ManifestDetail` returns early while a work loads, so a mount effect finds no
sentinel and never runs again. It also re-observes after each reveal, or a
sentinel that stays on screen never reports a new intersection and the list
stops growing.

**`content-visibility: auto` with `contain-intrinsic-size`** on `.canvas-list-item`
skips style, layout and paint for off-screen cards — it cut the per-frame layout
cost of writing transforms from 11.3ms to 7.3ms. It does *not* help the
drag-activation spike (measured: 558ms with it, 541ms without), so don't expect
it to. The dragging card overrides it back to `visible`, since it is transformed
every frame and can leave the viewport.

**`loading="lazy"` on thumbnails** with explicit `width`/`height`, which took a
271-canvas work from 271 image requests to 24.

## Asset import

`triggerAssetImport` kicks off a walk over the manifest's canvases
(`app/aws/lambdas/manifest/importAssets.js`). Each canvas is downloaded from the
source Image API, uploaded to the source bucket, waited on until the `iiif-image`
Lambda has produced its pyramid TIFF, then repointed at our own Image API.
Progress lives in `internal/import-status/{id}.json`, which is what
the UI polls and what `POST /manifests/{id}/import-resume` rewinds.

Two things about the shape of that walk, both learned the hard way:

**`IMPORT_CONCURRENCY` (10) canvases are in flight at once — a sliding window,
not batches.** The moment one finishes the next starts, so a single slow
conversion holds up nothing but itself. (Batching in tens would put a barrier at
every tenth canvas and make the whole run as slow as its worst member.) The slow
part of a canvas is waiting on the conversion, which another Lambda is doing, so
ten wait together rather than end to end.

Because canvases finish out of order, **progress is per canvas, not a cursor**.
`import-status.json` carries `done` (which canvases actually finished) and
`active` (`{index: phase}` for those in flight); `completed` is just `done.length`
for the overall bar. A failed canvas is deliberately left out of `done` so a
resume re-attempts it. `canvasImportState` in `ui/src/components/work/CanvasList.jsx` reads those and
falls back to the old `completed`/`currentIndex` cursor for a status object
written before this existed. Status writes are throttled (`STATUS_THROTTLE_MS`)
and serialized through one promise chain, so a slow write can't land after a
newer one and resurrect stale progress.

**The walk loops inside a single invocation** (`IMPORT_BUDGET_MS`, 10 minutes of
the 15-minute timeout) and only hands off to a fresh invocation when it runs out
of budget — draining what is in flight first, so everything below the handoff
index has been attempted. This is not just a speed choice:

> **Lambda's recursive-loop detection terminates a self-invoke chain after ~16
> hops.** It does so *silently* — no error, no log line, no failure destination.
> The import simply stops and the status object is stranded at `in-progress`
> forever. This is what repeatedly stalled large imports, and it is invisible
> unless you check the `RecursiveInvocationsDropped` CloudWatch metric.

Two defences, and both are needed: looping means a 271-canvas work takes **one**
invocation rather than dozens of hops, and `RecursiveLoop: Allow` on `ManifestFunction`
in `template.yml` opts the function out of the protection for the rare handoff a
genuinely huge work still needs. The walk is bounded by `MAX_CANVAS_INDEX` and
advances monotonically, so opting out is safe — that setting exists for exactly
this case. **Don't remove it**, and if imports start stalling silently again,
check that metric first.

A failed handoff now writes an `error` into the status object so the UI's
staleness check surfaces a Resume button instead of the import looking alive.

**The walk refreshes the collection when it finishes.** `fileNewWork` writes the
work's entry into the collection document at FILE time — before this walk has
copied anything — so the collection cached a label and a thumbnail still pointing
at the source, and nothing ever came back to correct them. The walk's periodic
writes pass `skipCollection`, and its last one does not, so that write refreshes
the work's entry: the copied thumbnail, the canvas count and the hash of the
finished manifest. The collection import has never had this problem: its
`WriteCollection` runs after every work is copied.

## Collection import

Paste one Collection URL on the Collections screen and get the collection plus
every work in it. `POST /collections/import/preview` looks at the source,
`POST /collections/import` creates the collection and starts a run, and
`GET /collections/{slug}/import` reports on it.

The run is **`ImportStateMachine`** (`app/aws/lambdas/import/`), not the
self-invoke chain in `importAssets.js`. Collections run to thousands of works,
which is exactly the case this file already said to copy PublishStateMachine
for, and the two pipelines are deliberately the same shape:

```
Plan ─→ ImportWorks ─→ WriteCollection ─→ Finalize
          (inline Map, MaxConcurrency 5)        ↘ RecordFailure ─→ Failed
```

**Every work id is minted in `Plan`**, before a byte is fetched, and written to
`plan.json`. That is what makes a retry idempotent: batch 7 always owns the same
ids, so re-running it overwrites the same manifest objects instead of minting a
second copy of every work. Only batch indices go into the state payload, which
keeps it kilobytes against the 256KB limit.

**Ten works per Map iteration, imported one at a time inside the task.** The
batching is not a throughput choice: a STANDARD execution has a **25,000-event
history limit** and each iteration costs ~6 events, so one work per iteration
would cap out near 4,000 works and a big collection would die mid-run with
nothing actually wrong. Ten keeps a 10,000-work import at ~1,000 iterations.
Concurrency then reads in the unit that matters — `MaxConcurrency: 5` is five
*works* in flight, each copying up to `CANVAS_CONCURRENCY` canvases, so roughly
50 concurrent requests at the source whatever the size of the collection. Our
own API could take far more; somebody else's may not.

A source that throttles us (429) or falls over (5xx) raises a **retryable**
ImportError, which the batch deliberately lets escape rather than catching per
work: no result object is written, the Map's Retry backs off, and the whole batch
re-runs — idempotently, because the ids were minted in Plan. Catching it per work
would record a few hundred works as permanently failed because the source asked
us to slow down. A 400 is never retried; the answer would be the same.

### The collection document is written twice, and never per work

1. **At the start**, synchronously in the POST, as an *empty* collection. An
   admin-created collection is allowed to have no members, so this is a valid
   state rather than a placeholder — and it means the collection is registered
   and resolvable from the moment the button is pressed.
2. **At the end**, in `WriteCollection`, built from the task results and **never
   from the plan**, so a work whose write failed is simply absent and the
   collection can never advertise a manifest that 404s.

**This is the whole answer to concurrent writes, and it is load-bearing.** The
single-work path calls `fileNewWork`, which does `ensureRoot()` →
`reconcileQuietly` → rewrite leaf + rewrite root. Running that a thousand times
concurrently is a thousand read-modify-writes of the same two objects with lost
updates guaranteed. So **collection import must never call `fileNewWork`.**
Instead it uses the split this file already draws: *authority* is each work's own
`partOf`, written inside its own task and touching only that work's object;
*projection* is the leaf and root, rebuilt once after the Map joins. Members are
ordered with the exported `sortMembers`, so "first member" — whose thumbnail the
collection borrows — means the same thing a reindex would make it mean.

Each task writes a distinct result key under
`internal/collection-import/{slug}/{runId}/works/{n}.json`, so nothing contends,
and progress is one `ListObjectsV2` — which is also what lets a page reload pick
a run back up. The run mutex is the conditional write on `status.json`, the same
`IfNoneMatch`/`IfMatch` pair the publish routes use.

### The works list fills in at the end

Every write a task makes passes `skipCollection`, so a work is not in the
works list until `WriteCollection` has run. Each task's result carries
everything that work's member entry needs, including the hash of the bytes
`writeManifest` reports having stored (never the in-memory copy, which
`writeManifest` normalizes on the way out). The progress banner covers the
wait.

`WriteCollection` also keeps any member the leaf already had that the run did
not produce, such as a work moved in on its own page mid-run. It writes the leaf
conditionally, because a curator's save may be rewriting it at the same moment.

> **`RecordFailure` runs `WriteCollection` too, best effort.** A run that died
> part-way has still filed every work it landed, because each work's `partOf`
> names the collection. Without this those works would be missing from the works
> list, and from publishing, until a reindex.

### Audio and video are dropped

> **On collection import only.** A/V uploaded through the UI is supported, and
> so is A/V in a **single-work** import (`POST /manifests/import`), which
> copies the source's stream — see **Importing a work with audio or video**
> below. Collection import still drops it with `imageCanvasesOnly`, pending a
> conversation about cost at collection scale.

`imageCanvasesOnly` (`app/shared/sourceFetch.js`) filters out every canvas whose
painting body is not `type: "Image"`, **before** the manifest is written, so a
dropped canvas never reaches S3. Passing them through was the alternative and was
rejected: the canvas would keep pointing at the source's streaming server, and a
published collection would then depend on a host we do not control.

A/V is per **canvas**, not per work — a source may hang supplemental images off
an A/V work — so a mixed work keeps its images and loses only what we cannot
host. A work left with no canvases at all is allowed; `triggerAssetImport`
no-ops on zero. The count is reported on the progress banner rather than being
silent. **This is temporary.** When A/V support lands, these works are
re-imported, and this filter is where to start.

### Known limits, all deliberate

- **Only the collection's `label` survives.** The source's `summary`,
  `provider`, `logo`, `requiredStatement`, `homepage` and `seeAlso` are dropped,
  because `buildCollectionDocument` takes only `{baseUrl, slug, label, members}`
  and reindex would wipe anything else. See the rule above about never adding
  collection state the manifests do not determine.
- **Nested sub-collections are skipped, not recursed into**, and counted.
  Recursion would make one paste an unbounded walk of somebody else's tree.
- **A paged source Collection is not followed.** Nothing in NUL's output pages,
  and the spec barely supports it.
- **No size cap.** A huge collection is a long run, not an error; the member
  count is shown before the curator commits.
- `import` is a **reserved collection slug** (`sanitizeCollectionSlug`, mirrored
  in `ui/src/lib/collectionSlug.js`), because `POST /collections/import` would
  otherwise be ambiguous with a collection legitimately named that.

## Audio and video

A single audio or video file uploaded on a work's page becomes one canvas. It
follows the same steps as an image, with a different worker in the middle:

```
UI ──PUT──▶ {source}/av/{workId}/{assetId}.{ext}
              │ S3 ObjectCreated (prefix av/)
              ▼
        AVTranscodeFunction ──writes──▶ media.json {status: "processing"}
              │ CreateJob (UserMetadata: stack, workId, assetId, kind)
              ▼
        MediaConvert ──writes──▶ {iiif}/av/{workId}/{assetId}/index.m3u8, segments, poster
              │ EventBridge: Job State Change COMPLETE | ERROR
              ▼
        AVTranscodeFunction ──writes──▶ media.json {status: "ready", streamUrl, duration, …}
                                                          ▲
UI polls media.json through IIIFDistribution ─────────────┘, then builds the canvas
```

**MediaConvert, not ffmpeg in a Lambda.** A long video does not fit in 15
minutes or 10GB of `/tmp`. Video is HLS with **Automated ABR**: MediaConvert
picks the rendition ladder from the source and never upscales, which is why
the video output has no width, height or bitrate, and why audio sits in its own
output joined by `AudioGroupId`. It also requires H.264 `QualityTuningLevel: MULTI_PASS_HQ`,
and that exact value: leaving it out and `SINGLE_PASS_HQ` are both rejected at
submit, which the first two deployed videos found. It also captures a frame at 3s (at 0s for a
clip shorter than that) as the poster. Audio is a single audio-only HLS output,
so both kinds share one code path and one body `format`.

**No new CloudFront distribution.** CloudFront's RTMP "streaming distributions"
were retired in 2020, and HLS is ordinary static files. `av/*` rides
`IIIFDistribution`'s default (cached) behaviour, which already has the CORS
headers hls.js needs; the only change was adding `av/*` to the bucket policy.
Segments are immutable. `media.json` is written `Cache-Control: no-cache`, so
`CachingOptimized` holds it for its 1s MinTTL and no longer.

**`av/` is outside both spaces on purpose.** Publishing rewrites only
`{base}/working/…`, so a published canvas points at the same stream as its
draft, just as it does for a TIFF, and publishing never copies media. There is a
test for this in `app/shared/__tests__/av.test.js`.

**The EventBridge rule filters on `userMetadata.stack`.** Every personal stack
shares the account's default bus, so without that filter each stack's function
would receive every other stack's job completions and write into the wrong
bucket's status keys.

**`media.json` is the whole interface**, like `info.json` for an image. The
Lambda writes `processing` *before* it calls CreateJob, so a completion event
can never be overwritten by a late "processing". The Lambda takes duration,
size and output paths from the COMPLETE event rather than guessing filenames.
For a frame capture, `outputFilePaths` names the last frame, which is the
poster. The UI derives the documents base from `manifest.id`, the base the
work was written under, rather than from `documentsUrl` in `/config.json`.

Canvas shape: a `Video` or `Sound` painting body with
`format: application/vnd.apple.mpegurl`, `duration` on both canvas and body,
`width`/`height` for video only, and the poster as `canvas.thumbnail`. Clover
recognizes HLS by that format or a `.m3u8` extension and lazy-loads hls.js.

Known gaps, all deliberate for a first pass:

- **Collection import still drops A/V** (`imageCanvasesOnly`). Single-work
  import copies it; see below.
- **No captions or transcripts.** WebVTT as a `supplementing` annotation is
  the natural next step.
- **Works-list thumbnails are image-service ids only** (`canvasThumbnailService`).
  An *imported* A/V canvas has one, because its poster is copied onto our Image
  API, and it falls back to that. An *uploaded* video's MediaConvert poster is a
  plain file, so a work made only of uploaded video shows none there. The
  collection thumbnail does fall back to the poster, via `manifestThumbnail`.
- **Deleting a work clears `av/{workId}/`** in both buckets. Removing a single
  canvas does not delete its media. The media comes back through recovery
  (below) as "ready to add", and discarding it there is what deletes it.

### Leaving the page: recovery and discard

A pending upload used to exist only in `AssetDropzone`'s state, so leaving the
page orphaned it. The transcode still ran and was paid for, and nothing could
find it again. **Nothing new is stored to fix this.** Three existing artifacts
already say everything the UI lost:

- the source listing of `av/{workId}/` says what was uploaded,
- each asset's `media.json` says how far it got,
- the manifest says which assets are already on a canvas.

`GET /manifests/{id}/media` (`mediaRoutes.js`, pure logic in
`unattachedMedia`) returns the difference. The dropzone calls it once on load
and shows each result as a pending item marked "uploaded earlier": still
transcoding, ready to add, or failed. An asset is "attached" when some
canvas's painting body id contains `/av/{workId}/{assetId}/`.

What leaving does now:

| Left… | Result |
|---|---|
| mid-upload, within the app | The upload keeps going (it is an SPA) and shows up via recovery on return, once it has finished. |
| mid-upload, by closing the tab | A `beforeunload` prompt fires, armed only while an upload is sending. If they leave anyway, the parts are aborted by the `AbortIncompleteMultipartUploads` lifecycle rule (3 days, both buckets). |
| after the upload | Nothing is lost. Recovery brings the item back, and the poll has no deadline any more. |

**Discard** (`DELETE /manifests/{id}/media/{assetId}`, behind a confirm) deletes
the source file and everything under `av/{workId}/{assetId}/`. It refuses with
409 while a canvas plays the asset. A job still running when its asset is
discarded writes outputs afterwards. The transcode Lambda checks that the
source still exists when the job completes (`sourceKey` is in the job's
`UserMetadata`), and deletes the outputs if it does not.

`media.json` carries the original `filename`, because the source key is a
random id. The UI sends it as `x-amz-meta-filename`, URI-encoded because header
values must be ASCII. The Lambda copies it in at submit time and carries it
forward on completion.

A source object with no `media.json` after 15 minutes
(`STATUS_MISSING_AFTER_MS`) is reported as an error, not "processing". The
Lambda writes that file within seconds of the upload, so its absence means that
invocation died, and the item should not spin for ever.

Not covered: a mid-upload **resume**. Amplify resumes a multipart upload only
for the same key within an hour, and our keys are random per attempt.

> **Not yet run against a live stack.** Verified by the unit tests, esbuild and
> `sam validate --lint` only. The first deploy is where the job settings meet
> MediaConvert's validator, and where the managed runtime's
> `@aws-sdk/client-mediaconvert` is first resolved.

### Importing a work with audio or video

`POST /manifests/import` hosts a source's audio/video by **copying its stream
verbatim** into `av/{workId}/imported-{canvasIndex}/`. There is no transcode
and no MediaConvert bill, and nothing is lost to re-encoding. It handles HLS
(NUL's streams) and a single browser-playable file (MP4, MP3, WebM, AAC).

> **Before this, single-work import did not drop A/V at all.** Only collection
> import called `imageCanvasesOnly`. On this route the image copy found no image
> service on a Sound/Video canvas, logged "skipping", and counted the canvas as
> done, so it kept pointing at the source's streaming server and was published
> that way. Works imported like that are not migrated; re-import them.

Three stages, and the split is deliberate:

1. **Screening** (`screenAvCanvases`, `app/shared/avImport.js`) runs in the
   preview **and again** in the import, because the manifest comes back from the
   browser. It fetches the playlist tree (playlists only, never segments), and
   removes every A/V canvas we cannot host *before the manifest is written*. That
   is the same place `imageCanvasesOnly` works, so a foreign stream never reaches
   S3. What it removed, and why, goes on the import status as `skipped`. The
   preview lists it before Import is pressed, and the work page lists it after.
2. **The copy** (`copyAvCanvas`, `app/shared/avCopy.js`), dispatched from
   `copyCanvasAsset`, so the existing walk (its concurrency, budget, handoff and
   resume) needed no changes of its own. Playlists are rewritten to point inside
   the copy. For a normally shaped stream that changes nothing: a test checks it,
   and a dry run against NUL's live streams produced byte-identical playlists. The
   canvas body is repointed only after every file is written.
3. **Derivatives.** The poster (`canvas.thumbnail`) also stands in for
   `placeholderCanvas`. With an Image API service (NUL's have one) it goes
   through the **image pipeline** (`copyImageService`, shared with image
   canvases), landing at `image/{workId}/{n}-poster` on our own service. Its
   thumbnail asks for an exact `{w},` size (`posterThumbnail`), never `!w,h`.
   The first version fetched the thumbnail URL the source advertised instead.
   For NUL's Bienen video that is `!300,300` on a 320×240 frame, which NUL's own
   server refuses with 400 "requires upscaling". The poster was dropped, and the
   manifest thumbnail was left on NUL with nothing of ours to replace it. A
   plain-URL poster is copied as a file beside the stream. With neither, both
   are removed rather than left pointing at the source. The *work's* thumbnail
   is separate; see below.

**We only copy what an anonymous stranger could already fetch.** No request
carries a cookie or token. Never add one "to make it work": that is exactly how
Institution-only media would leak into a publicly served bucket. Refused, with
the reason recorded:

| Refused | Why |
|---|---|
| HTTP 401/403 | Restricted by the source. NUL's Institution-only streams return 403, verified live. |
| An advertised IIIF Auth service (v1 or v2) | Checked *before* fetching, and a 200 does not override it: the Auth spec lets a server answer with a degraded substitute at the same URL. |
| `#EXT-X-KEY` with `METHOD` other than `NONE` | Encrypted; copying the key would copy their protection away. |
| A media playlist with no `#EXT-X-ENDLIST` | Live or unfinished: nothing finished to copy. |
| DASH, or a file a browser cannot play | Needs transcoding, which is a separate, costed decision. |

`hls.js` follows every reference, not just bare lines: `#EXT-X-MAP` (an fMP4
init segment; miss it and nothing plays), `#EXT-X-MEDIA` (a separate audio
track; miss it and the video is silent) and `#EXT-X-I-FRAME-STREAM-INF`. A file
under the master's directory keeps its relative path. Anything else is renamed
under `_ext/` by a hash of its URL:

- another host, or a path above the master
- any character outside `[A-Za-z0-9._~-/]`, because a key containing `%20` is
  requested through CloudFront as `%2520`

The hash is stable, so a retry writes the same keys. Query strings are dropped.

Limits, all deliberate for now:

- **One canvas's copy must finish inside one invocation** (15 minutes). The
  walk hands off between canvases, not within one. At the source's bandwidth
  that is many GB, but a very long high-bitrate stream could hit it.
- **Supplementing annotations** (captions, transcripts) on an imported A/V
  canvas are left as they are, still pointing at the source.
- **Restricted *images* are not screened yet.** An Institution-only image
  returns 200 for `info.json` and 403 for every size, so the image copy fails
  and offers a Resume that can never succeed. Screening images the same way is
  the follow-up.
- Screening runs inside the 30s API Gateway limit, before anything is written;
  a very slow source could 504 there, and retrying is safe.

## What an imported work keeps, and what it does not

Both import paths — `POST /manifests/import` and the collection state machine —
run `localizeStructuralIds` (`app/shared/sourceFetch.js`) after setting the
manifest's own id. It re-mints **Canvas, AnnotationPage, Annotation, annotation
`target` and the whole `placeholderCanvas` subtree** off our own base:

```
{manifest base}/canvas/{n}
{manifest base}/canvas/{n}/page/{i}
{manifest base}/canvas/{n}/annotation/{i}
{manifest base}/canvas/{n}/placeholder…
```

That shape matches what the UI mints for an uploaded canvas
(`ui/src/lib/canvasAssets.js`), so imported and uploaded works finally agree.
Derived from the canvas **index**, not a timestamp, so a resumed or retried
import re-mints exactly the same ids and running it twice is a no-op. A later
reorder does not renumber them: an id records identity, not position.

> **Originally only the top-level `id` was rewritten**, which left an imported
> work carrying the source's identifiers for everything inside it. That was never
> a decision, just an omission, and it is worth knowing why it mattered. Those
> ids *dereference*: NUL's `…/file-sets/{uuid}?as=iiif` returns their real
> Canvas, whose painting body points at their image service — so our manifest
> claimed to be their canvas while serving different pixels. It also broke the
> rule that a document under `working/` links only to other `working/`
> documents, because publish rewrites URLs under OUR base and passes foreign ones
> straight through into published output. And importing one source work twice
> produced two of our manifests containing identical canvas ids.
>
> **Works imported before this are not migrated.** Re-import them; nothing
> auto-heals, deliberately, because silently changing the ids of an
> already-published work is worse than leaving it alone.

What is deliberately **left pointing at the source**, because it is *about* the
source: `seeAlso` (provenance), the source's own `partOf`, `homepage`,
`provider`, `logo` and `rights`. On a real NUL manifest this takes the
source-API references from 18 to 2: `seeAlso` and their `partOf`.

### The work's thumbnail is copied, not chosen for it

A manifest's `thumbnail` is the source's choice of image for the whole work.
At NUL that is a chosen file set for an image work, or a chosen poster or image
for an A/V work. The spec ties it to no canvas, and elsewhere it need not be one
of the canvases at all. Both import paths therefore copy **that image** onto our
Image API as an asset of its own (`copyManifestThumbnail`, `app/shared/assetCopy.js`),
at `image/{workId}/thumbnail`:

- through its Image service when it has one, which serves its largest size on
  request,
- otherwise from its plain URL, which is the NUL case: `…/works/{id}/thumbnail`
  is a plain JPEG with no service.

It is served at the size the source declared, as an exact `{w},` request.

> **It used to be replaced instead**, by the first canvas thumbnail we had
> copied. That was a guess made on the curator's behalf, and with several
> posters on an A/V work it was an arbitrary one. It is also what left the DC
> API's thumbnail URL in published output: when no canvas thumbnail had been
> copied, there was nothing to replace it with, so it stayed.

The source having no thumbnail means we have none; nothing is invented (the
collection list's display still falls back to the first canvas, via
`manifestThumbnail`). A thumbnail that cannot be copied is **removed** rather
than left linking to the source, and the outcome is on the import status as
`thumbnail: {status, error}`. Removed can mean restricted, unreachable, or a
format the converter cannot read. `writeManifestItems` carries that removal
through, because it used to copy `thumbnail` across only when present, which
would have quietly restored the source's link.

NUL serves a work's small thumbnail anonymously even for Institution-only
works, by design, so that thumbnail *is* copied. The rule is still "only what an
anonymous stranger could fetch"; the restricted media itself is not.

## Collections

A work belongs to **exactly one** Collection, changed from the work's own page
via an explicit Move (`LinkingPanel` / `MoveWorkDialog` in
`ui/src/components/work/`). Collections are real IIIF Presentation 3.0
Collection documents in the IIIF bucket, in both spaces:

| | Key |
|---|---|
| Leaf | `{space}/presentation/collection/{slug}/collection.json` |
| Root | `{space}/presentation/collection/index/collection.json` |

There is no uncollected state. Creating a work names a collection — admins
included — and `canMoveWork` refuses a move with no destination. That is what
makes per-collection publishing well defined: with a work in several
collections, "publish this collection" has no single answer for a shared
manifest.

**Membership is authoritative in each manifest's `partOf`. EXISTENCE is
authoritative in the root document.** Those are two different questions, and
splitting them is the load-bearing decision:

- *Which works are in a collection* is still derived from the manifests, so
  `POST /collections/reindex` can repair it from the corpus alone.
- *Which collections exist* is not derivable — an admin-created collection can
  legitimately have no members and nothing in the manifests records it. The root
  document is the register. Reindex therefore **merges**: corpus membership
  union root-declared existence, pruning only what neither knows.

Collections are created and deleted **only by an admin, only on the Collections
screen** (`POST /collections`, `DELETE /collections/{slug}`). Nothing else
instantiates one:

- The Move dialog is selection-only. `handleManifestCollectionRoute` rejects a
  slug the root does not already list, so a work can never conjure a collection
  as a side effect of being saved.
- Emptying a collection does **not** delete it — the leaf is rewritten with
  `items: []`, which the spec permits. This reverses the original "a collection
  with no items ceases to exist" rule.
- `DELETE` refuses a non-empty collection rather than cascading. A cascade would
  rewrite every member's `partOf` — a fan-out write that is easy to trigger by
  accident and hard to undo.

Older notes elsewhere may still describe the auto-delete rule; this section is
the current one.
- `POST /collections/reindex` is a *pure function of the manifest corpus*, so
  any projection damage — a partial write, a hand-edit, a base-URL change — is
  repaired by one call. Under the reverse design a lost object would be
  unrecoverable data loss.

**This applies to the WORKING space only.** `CONTENT_HASH_KEY` on a
published leaf's members is state a *publish event* determines, not the corpus
— so published documents are written by a publish run and by nothing else, and
repair never touches them. That keeps reindex a pure function of the working
corpus, exactly as it always was.

The last point is a constraint, not just a property: **never add collection-level
state that the manifests do not determine** — except in the root register,
which is already where the two such facts live: that a collection exists, and
its label. The moment a collection needs a curator-authored description, reindex
would destroy it and this design needs replacing with real storage. For the same
reason every derived value must be recomputable — "first member" for a borrowed
thumbnail means *first after sorting by label then id*, not first added.

**A collection's languages are that exception.** `LANGUAGES_KEY`
(`https://nulib-ds.github.io/understory/ns#languages`) is an ordered array of
BCP 47 tags, most preferred first: `["en", "fr"]` says English values come
before French. Every work in the collection takes the list as its own; nothing
is written into the manifests.

- It is curator-set (`PUT /collections/{slug}/languages`, by the people who
  publish the collection, `canSetCollectionLanguages`). The manifests cannot
  determine it.
- So it is stored on the collection's entry in the **root**, beside the label,
  and copied onto the leaf. `rootCollectionSummaries` reads it, and the builders
  write it (`buildCollectionReference`, `buildCollectionDocument({languages})`).
- Every rebuild passes the root's list through: reconciliation, reindex, a
  reorder, the collection import's `WriteCollection` and the publish run. A
  rebuild that left it out would erase the leaf's copy until the next one. The
  published leaf and root carry it too, so a site can read which languages a
  collection is described in.
- It is an absolute IRI, never `understory:languages`: a compact IRI needs an
  `@context` entry, which breaks Clover (below).
- The route writes the root first, because the root is the authority. If the
  leaf write then fails, the next save rebuilds the leaf from the root.

**Label and id are two independent fields.** The label is a display string in
any script and is free to change; the id is ASCII, chosen once at creation, and
changeable by no route. The UI prefills the id from the label
(`ui/src/lib/collectionSlug.js`) and the API validates what it is given —
`sanitizeCollectionSlug` — but the server never derives one from the other.

That derivation used to exist, and it is worth knowing why it went: it made a
mutable display string into a permanent identifier, so renaming was impossible
by construction, and it meant a collection could not be named in a non-Latin
script at all — "日本語資料" reduced to the empty string and threw. `index` is
still reserved as an id. Because a valid id cannot begin with `_`, it is also
structurally unable to collide with the reserved `_`-prefixed index segments in
`search.js`.

Our `partOf` entries are marked with
`"https://nulib-ds.github.io/understory/ns#managed": true` — an **absolute
IRI** (`MANAGED_KEY`), never a compact one.

> A compact IRI needs its prefix declared in `@context`, as an inline
> term-definition object. That is valid JSON-LD 1.1 and it **breaks Clover**.
> Clover normalizes http→https across `@context` by calling `.replace()` on
> every entry, guarding only against null — so an object entry throws
> `r.replace is not a function` and the viewer never renders. Canopy uses
> Clover, so it would break consumers of anything published, not only this
> app's own preview. An absolute IRI expands on its own, so `@context` stays
> the bare presentation string and there is nothing to trip over. A test checks
> that every `@context` we emit survives Clover's normalization.

An imported manifest's own `partOf` (Northwestern's, say) is preserved verbatim
and never shown as one of ours; `isManagedPartOfEntry` matches on marker-or-path
**and** requires the id to sit under our own base URL, which is what stops us
claiming a collection belonging to another Understory deployment.

The works list has no Collection column: every row on a collection page is in
the same collection. It has a **Status** column instead, showing each work's
sync state, and that column is always visible rather than hover-revealed like
the actions cell — a status you have to hover to see is not a status.

The empty-filter row survives from the old collection filter, retargeted to the
`q` filter: when a filter hides every row the table must still render its
header, or the control disappears with the rows and there is no way to undo it.

Routes: `GET /collections` (one GetObject; creates the root if absent),
`GET /collections/{slug}/search` (the live search index; see **Search index**),
`GET /collections/{slug}/works` (served from the two leaves; carries the collection label and
whole-collection sync counts so the page needs one request),
`GET` and `PUT /collections/{slug}/languages` (the collection's languages, above),
`PUT /manifests/{id}/collection` (a move), the three publish routes under
`/collections/{slug}/publish`, the three import routes
(`POST /collections/import/preview`, `POST /collections/import`,
`GET /collections/{slug}/import` — see Collection import above), and
`POST /collections/reindex` (full rebuild + prune, member hashes included). Reconciliation reads the
**union** of current and desired slugs — never the diff, which would let a retry
short-circuit after a partial failure — and writes leaves, then the root, then
deletions, so the root never advertises a collection whose document 404s. Every
leaf and root write is conditional on the version it read (see **The works
list**). Reconciliation failure returns 200 with `reconciliation.ok: false`: the
authoritative write already succeeded, so reporting failure would be false in the
direction that matters.

`POST /collections/reindex` reads the whole corpus behind API Gateway's hard
30 s integration timeout, so at a few thousand works it will 504 at the gateway
while the Lambda runs on. It is a rare repair rather than an everyday action —
every save keeps its collection's leaf current, and publishing has its own state
machine — but if it needs to scale, the pattern to copy is PublishStateMachine,
not the self-invoke chain in `importAssets.js`.

## Roles and permissions

Two roles, both Cognito Groups, assigned independently — they are a matrix, not
a ladder. A user can hold both; `admin` simply wins wherever they disagree.

| Group | Can |
|---|---|
| `admin` | Everything, including the Users section and `POST /collections/reindex` |
| `editor` | Full control of works inside the collections granted to them, **including publishing them** |
| *(none)* | Sign in and read. No writes at all. |

The Users screen shows a third checkbox, **User**, always checked and always
disabled. It is not a group: it is what holding none of them means, and nothing
is written for it. `normalizeRoles` drops it if a client ever sends it.

A **grant** is a group named `collection:<slug>`. Colon, not hyphen: a slug
contains hyphens, so a hyphen separator would be ambiguous, and Cognito's
GroupName pattern permits Unicode punctuation.

**Why groups and not a permissions document.** Group membership rides in the ID
token as `cognito:groups`, so every authorization decision is a pure function of
claims the JWT authorizer has already verified — no lookup, no store to keep
consistent with Cognito, nothing to cache or invalidate.

The cost is the one thing that will confuse you: **a grant does not take effect
until the user's token is reissued** — their next sign-in, or within the hour
when it refreshes. The Users page says so after every save. Don't "fix" this by
adding a server-side lookup; that trades the whole benefit for an edge case.

### The rules

All of it is in `app/shared/access.js`, which is pure and unit-tested
(`app/shared/__tests__/access.test.js`). Routes call it; they never re-derive a
decision themselves.

- **Reads are scoped too.** You see the collections you hold and the works
  inside them; no role and no grant means an empty app. Every enumerating
  endpoint filters: `GET /manifests/{id}`,
  `GET /manifests/{id}/import-status`, `GET /collections` and
  `GET /collections/{slug}/works`.
- **A grant without a role is read-only sight** of that collection. That is how
  you show someone a collection without letting them change it, and it falls out
  of the model rather than needing a third role.

### What read scoping does and does not do

It bounds what the **dashboard enumerates**. It does not make anything secret.

IIIF documents are anonymously readable on purpose — Clover fetches manifests
unauthenticated, and public resolvability is the product. They are served
through `IIIFDistribution`; the bucket blocks public access and grants reads
only to CloudFront. An individual manifest and any collection document return
200 to anyone; the bucket itself is not reachable. The root collection is
therefore a public index of every collection and its members, walkable by anyone
with the URL.

So scoping stops a signed-in user discovering the corpus **through the app**.
Anyone holding a manifest URL can still read it. Don't describe this as
confidentiality; if that is ever actually needed, it is a bucket-policy and
viewer-architecture change, not an API one.
- **Editing a work** (`canEditWork`) needs a grant on the collection it is in.
- **Creating a work** (`canCreateWork`) requires **exactly one** collection, from
  everyone — an admin included. There is no uncollected state to land in, and an
  editor must hold the collection or they would create something they instantly
  could not edit. The Add Work modal no longer asks: the collection is the page
  you are on.
- **Moving a work** (`canMoveWork`) requires a grant on **both** ends. Pulling a
  work out of someone else's collection and pushing one into someone else's are
  the same kind of act, and an editor may do neither. Re-filing into the
  collection a work is already in is a no-op, so it asks only for what an
  ordinary edit asks.
- **Publishing a collection** (`canPublish`) is admin, or an editor holding that
  collection. Deliberately *not* admin-only the way `canReindex` is: that stayed
  with admins because rebuilding the projection rewrote every collection
  document, and a publish rewrites exactly one — the one the editor was granted.
- **An admin cannot remove their own admin role** (`canAssignRoles`). This is
  what makes the pool un-lockable: the only call that reduces the admin count is
  one admin demoting another, which by definition leaves the caller behind, so
  no sequence of API calls reaches zero admins. The Users screen disables that
  one checkbox — the other two on the same row stay live, so an admin can still
  give themselves `editor`.
- The last-admin check in `users.js` is now a **backstop**, not the primary
  guard: with self-demotion refused it cannot normally fire. It catches the
  admin count being reduced outside the app (an account deleted in the Cognito
  console).

The self-guard compares `principal.sub` to the target's Cognito `Username`.
Those are the same value in this pool — `UsernameAttributes: [email]` makes the
email an alias, so `Username` is the generated UUID. Verified against the
deployed pool, not assumed; if the pool's username config ever changes, this
comparison is the thing that breaks.

### Gotchas

- **A new member term is not live until a reindex.** A collection member only
  gains a new extension term when that work is next saved, or when
  `POST /collections/reindex` rebuilds every leaf. Until then a member written
  before the content hash existed has none, and so shows as **changed** in the
  works list. That is the safe direction, but it looks alarming after a deploy.
- The sign-in showcase is built from the **unfiltered** corpus. Deriving it from
  one caller's visible subset would let whoever triggered the rebuild shrink
  what every anonymous visitor sees.
- API Gateway's HTTP API JWT authorizer serializes a multi-valued claim as the
  string `"[admin collection:eis]"`, **not** as JSON. `parseGroupClaim` handles
  that, a real array, and a bare string. Get this wrong and every group silently
  becomes invisible — which fails open on reads and closed on writes.
- The UI has its own copy of the group parsing in `ui/src/lib/session.js`. It
  exists only to shape the UI (hide a section, require a field). The server
  re-derives everything; nothing in the UI enforces anything.

### Bootstrapping

`admin` and `editor` are declared in `template.yml`; grant groups are created on
demand by the API. A fresh stack has **no members in any group**, so nobody can
reach the Users section — the first admin has to be seeded out of band:

```bash
aws cognito-idp admin-add-user-to-group \
  --user-pool-id <pool-id> --username <cognito-username-uuid> --group-name admin
```

`--username` is Cognito's own UUID, not the email: the pool sets
`UsernameAttributes: [email]`, so the email is an alias. `aws cognito-idp
list-users` shows both.

## Lambda runtime SDK

`External: "@aws-sdk/*"` in the esbuild config means every AWS SDK client is
resolved from the **managed** `nodejs22.x` runtime at
`/var/runtime/node_modules`, not bundled. `client-cognito-identity-provider` is
there — verified by esbuild resolving it from that exact path during a build.

Two things that will mislead you if you go looking:

- The **container base image** (`public.ecr.aws/lambda/nodejs:22`) ships *no*
  AWS SDK at all. Probing it tells you nothing about the managed runtime.
- Trying to *bundle* an SDK client fails: esbuild resolves it from
  `/var/runtime/node_modules`, where only `dist-cjs` exists, and then cannot find
  the `@smithy/core` ESM submodules it references. Leave the glob alone.

## Coding Style & Naming Conventions
Use CommonJS modules (`require`/`module.exports`) and 2-space indentation in all Node.js code under `app/`. The UI (`/ui`) uses ESM and JSX. Prefer descriptive, dashed directory names and camelCase identifiers. Strings default to double quotes; async work uses `async`/`await`.

## Design Conventions

The UI is built on Radix Themes (`accentColor="iris"`, `grayColor="mauve"`, `scaling="110%"` in `ui/src/app/layout.jsx`; `AuthGate` nests a `Theme` carrying the instance's `AccentColor`, and an instance's `branding/theme.css` may redefine the scales outright). Reach for a Radix component before hand-rolling one, and use theme tokens (`--gray-N`, `--accent-N`, `--space-N`, `--radius-N`) rather than literal colors or pixel values. Never hardcode a hex — it will not follow the theme.

**Page headings.** Every section gets one centred heading via `PageHeading`
(`ui/src/components/PageHeading.jsx`), which carries `.page-heading`. That
class owns the typography: the size falls between Radix's steps, so it lives in
CSS rather than in a `size` prop.

A work's page is the exception. It opens with a small "Back to <collection>"
link (`.work-back-link`), and its heading is the Clover viewer's own: the
Document toolbar's title (`.clover-template-document-title`, an `h2`), restyled
in `App.css` with the same treatment as `.page-heading`, in black. It shows the
title in the viewer's language (the collection's preferred one) and is not
editable; the title is edited in the Metadata tab's Title section, where every
language has a lane.

Two traps:

- Radix's `Text` accepts `as` of `span | div | p | label` **only**. Anything else
  is silently rendered as a `<span>` — no error, no warning. That is how the work
  title ended up not being a heading element. `PageHeading` uses
  `<Text asChild><h2>` instead.
- They must carry `font-family: var(--heading-font-family)` explicitly. These
  render as Radix `Text`, whose default family is Google Sans — which is loaded
  at **400/500/600/700 only**, so a `font-weight: 800` on it is *synthesized*
  into a smeared faux-bold rather than refused. Google Sans Flex Variable
  carries a real `1 1000` weight axis and is the only way to get a true black.
  Verify with `document.fonts.check('800 44px "<family>"')` before assuming a
  weight exists; enumerate `CSSFontFaceRule`s to see what is actually declared.

The `<h1>` is the "Understory" wordmark in `AppShell`, so page headings are `h2`.

**Interactive surfaces.** Any surface a user grabs, drops onto, or otherwise manipulates directly — drag handles, dropzones, and similar affordances — uses a muted gray at rest and a muted accent on hover. Use the shared tokens from `ui/src/App.css` rather than repeating the scale steps:

```css
background-color: var(--interactive-surface);        /* --gray-3   */
color: var(--interactive-surface-text);              /* --gray-11  */

/* on hover */
background-color: var(--interactive-surface-hover);  /* --accent-3 */
color: var(--interactive-surface-text-hover);        /* --accent-11 */
```

Pair them with `transition: background-color 0.15s ease, color 0.15s ease`. A surface that also has an *active* state (mid-drag, for example) should read one step stronger than hover — `--accent-4` — so the live target is unmistakable. Current examples: `.canvas-drag-handle` in `ui/src/App.css` and `.asset-dropzone` in `ui/src/components/AssetDropzone.css`. The dropzone rests a step lighter, on `--gray-2`, because it is a large area and `--gray-3` reads as heavy at that size; its hover follows the convention.

The same gray-to-accent idea applies to **editable text** (`.canvas-label-editable`), which has no resting background and only lights up on hover. Use the *alpha* step `--accent-a3` there rather than the solid `--accent-3`: that highlight sits over cards, table rows and the page background, so it has to blend with whatever is behind it.

**HTML in values.** A work's summary and its metadata *values* may be IIIF
HTML (Presentation 3.0 §4.5); labels may not. `InlineTextEditor`'s `html`
prop renders a valid value as HTML at rest and shows its raw markup once
clicked into. Validity is the spec's, not a browser's: first character `<`,
last `>`, well-formed XML — so a bare `&` or `&nbsp;` keeps a value as plain
text. **One deliberate exception:** an `<a>` with an unquoted `href` (which
NUL publishes, and every imported Fava work carries) is read as if quoted,
with the URL's `&` escaped — at parse time only; the stored value is never
rewritten. Rendering goes through `ui/src/lib/iiifHtml.js`,
which builds React elements from the spec's whitelist (`a b br i img p small
span sub sup`; `href` on `a` limited to http/https/mailto, `src`/`alt` on
`img`) and never uses `innerHTML`.

**Language of values.** `label`, `summary`, and the `label` and `value` of each
`metadata` (and `requiredStatement`) entry are IIIF language maps (Presentation
3.0 §4.4). `ui/src/lib/languageMap.js` is the one place that reads and writes
them:

- **Reading follows the spec's algorithm**, not "the first key":
  `resolveLanguageMap(map, preferences)` returns the values to show and the key
  they came from. On the work page the preferences are the collection's
  languages in order (see **Collections**), then the browser's, through
  `WorkLanguageContext` (`ui/src/lib/workLanguage.js`). That decides the title
  in the page heading, the label of a canvas still importing, and the language
  the Clover viewer reads in (the collection's preferred one).
- **Writing touches one key.** An edit goes to the key the text was shown from
  (`writeLanguageValues`), and every other key is carried through, so a manifest
  with `en` and `fr` keeps both and a `none`-only manifest stays `none`-only.
  Nothing rewrites stored manifests. Text the app makes up itself (a new
  metadata field, a canvas named after its file) is written under `none`.
- **Nothing deletes a language.** Clearing a value takes it out of its
  language's array, and a language left with no values is written to the
  working manifest as `[]`, never removed. The gap stays visible to fill.
  Publishing takes empty languages out (`pruneEmptyLanguageValues`, below), so
  a published document never carries one. An open value or field name has a
  Clear button for this, so emptying one never means deleting every
  character. The only delete on the Metadata tab is a metadata card's Remove
  field, for a whole entry.
- **They ask first** (`ConfirmIconButton`, `ui/src/components/`), and so does
  a canvas card's Remove asset on the Assets tab. The first click arms the
  button as a red "Clear value?", "Remove field?" or "Remove asset?" in the
  same place, and the second click acts. Clicking elsewhere or pressing Escape
  disarms it. Remove field and Remove asset both sit in their card's top-right
  corner.
- **The Metadata tab is field cards with language lanes**
  (`ui/src/components/work/MetadataPanel.jsx`), in four sections kept apart
  because they are different things in the Presentation API, each headed by
  its everyday name and its property:
  - Title (`label`) and Description (`summary`), the work's own;
  - Metadata (`metadata`), its field-and-value pairs, one card each, with Add
    field;
  - Required statement (`requiredStatement`), at the bottom and read-only.

  Each card has a lane for every language that is turned on, and no heading of
  its own: the section names the property, and a field's name is its `label`,
  which each lane already shows in that lane's language. A lane shows exactly what the
  manifest stores under that key, so the language is said once, by the lane,
  never beside each value.
  - The lanes are the collection's languages in its order, then any other
    language the work uses (its toggle dashed: outside the collection's set),
    then None.
  - Checkboxes at the right of the work page's section row, on every tab,
    show and hide lanes (`LanguageChips`). They sit in one track styled like
    the section switcher's SegmentedControl beside them, but any number can
    be on: a checked language's segment is lifted out of the track like a
    selected item, an unchecked one is left in it, and no line divides one
    from the next. Each shows a checkbox and the language code
    alone; the language's name is in its tooltip and accessible name. The
    track has no visible label; for assistive technology the group is named
    "Show languages". That is the viewer's choice and stores nothing: a hidden
    language's values stay in the manifest and are still published, and each
    toggle's tooltip says so. The choice holds whichever tab is open. The
    preferred language is named in its toggle's tooltip and accessible name.
    None is on by default only where the work has text with no language. The
    work page holds the lane state (`useLanguageLanesState`,
    `ui/src/lib/workLanguage.js`) and passes it down through
    `LanguageLanesContext`, so the toggles and both tabs read one object.
  - The **Assets** tab uses the same lanes for each canvas's `label`
    (`SortableCanvasCard`). The lanes are `MapLanes`, shared with the Title and
    Description cards (`ui/src/components/work/LanguageLanes.jsx`). A canvas
    label is optional, so even its last value can be cleared.
  - A lane is marked by its language code alone, muted. The toggles' tooltips
    name each language in full.
  - An empty lane offers "Add Français" or "Add None", which opens an editor
    for that language. "Add value" opens an empty editor too. No placeholder
    text is ever written.
  - **An empty metadata entry is never written.** Add field opens a draft card
    in the page only, with an "Add …" button in every lane. It is written as a
    new entry when its first name or value is saved. Every metadata save also
    leaves out any entry with no non-empty name or value in any language, so
    clearing the last of a field's text removes the field. An entry that is
    written keeps a key in each of its maps, as the API requires: `[]` under
    the preferred language (or `none`) where it has none.
  - A language lane with no values of its own, in a field whose values are
    under `none`, carries an accent info mark beside "Add value". Its tooltip
    says "Shows the None value". By the spec's algorithm a
    reader whose language a field lacks is shown its `none` values, so a date
    under `none` reads the same in English and French.
- Language names come from `Intl.DisplayNames` in the language itself
  (`languageAutonym`: `fr` is "Français"), and in the viewer's own language
  where a gloss helps (`languageName`, in tooltips). Rendered text carries a
  `lang` attribute from its key.
- A collection's Languages tab (`CollectionLanguagesPanel`) sets the list: add a
  tag, move it up or down, remove it. Removing a language from the list changes
  no work; its values stay, shown in a dashed lane.
- Not yet language-aware: the works list, collection documents and the search
  index, all of which take one string through `extractLabel`
  (`app/shared/language.js`); and annotation bodies, which carry `language`
  beside `value` rather than in a map (§4.4).

The helper is ESM with no dependencies, so `app/shared/__tests__/uiLanguageMap.test.js`
imports it directly.

**Metadata field spacing.** Field groups in the Metadata and Layout panels — Description, Additional fields, Display — are separated by **2rem**, via the shared `.metadata-fields` class in `ui/src/App.css`. Add new fields as children of that container rather than giving them a `gap` prop of their own, and the spacing comes for free. The fields are visually distinct blocks with their own small label-to-control spacing (`mb="1"`), so they need noticeably more room between groups than a default Radix gap provides.

**Comboboxes and popups.** Radix Themes has no combobox, and neither `DropdownMenu`
nor `Popover` can back one: both move focus into the popup, which makes typing
impossible. Build one as a plain absolutely-positioned `<ul role="listbox">`
anchored to a `position: relative` wrapper, with
`onMouseDown={e => e.preventDefault()}` on every option so focus never leaves the
input (which also means no ref and no document listener). Note
`.rt-TextFieldRoot` has a **fixed height and does not wrap**, so chips belong
above the field, not inside it. Radix `Card` sets `contain: paint`, so anything
the Clover viewer stacks is trapped in its own stacking context and a modest
`z-index` on the listbox is enough.

> There is no live example in the tree any more. `WorkCollectionsField` was the
> worked one until a work became a member of exactly one collection, at which
> point a 350-line control for editing a *set* had no problem left to solve and
> was replaced by a Move dialog. The rule above still holds for the next one.

Any rule that overrides `.canvas-label-editable` (which sets
`align-self: flex-start`) must use a two-class selector so it wins regardless of
source order, and must live in `ui/src/App.css` — component stylesheets under
`ui/src/components/` load *before* `App.css`, so an equal-specificity override
there would silently lose.

**`ui/src/app/layout.jsx` is the only place that imports global CSS**, in one
ordered list: Radix, the fonts, `index.css`, the component sheets, and
`App.css` last. An instance's `branding/theme.css` comes after all of them:
`AuthGate` appends it to `<head>` at run time (`ui/src/lib/branding.js`). Next loads a layout's CSS before the CSS of the pages beneath
it, so a stylesheet imported from a component would land *after* `App.css` and
reverse that order. Add a new sheet to that list, never to a component, and do
not split `App.css`: its fluid-scale and token blocks must load exactly once.

**Fluid scale — read this before writing any pixel value.** Nothing on the page
is a fixed size. One viewport-driven unit in `ui/src/App.css` drives type,
spacing, control heights, radii and the container together: **0.95x at 1024px
wide, 1.10x at 1600px, 1.35x at 2560px**, clamped outside that range. 1600px is
the anchor — at exactly that width the page renders identically to the old fixed
design.

Radix's own `scaling` prop is *not* the lever, and cannot be. It is a **unitless**
multiplier (every token is `calc(Npx * var(--scaling))`), and CSS cannot multiply
a length by a length — feeding it `vw` invalidates all 42 token declarations and
collapses the theme. Both tricks for extracting a unitless number from `vw` are
out: `calc(100vw / 1px)` is unsupported in Firefox, and `tan(atan2(1vw, 1px))`
rides an open Firefox precision bug. So `App.css` bypasses `--scaling` and
redefines `--space-*`, `--font-size-*`, `--line-height-*`,
`--heading-line-height-*` and `--radius-*` against a fluid *length*.

**There are two units and they are not interchangeable:**

| | value at 1600px | multiplies |
|---|---|---|
| `--u` | 1.10px | Radix's base numbers (4, 8, 12, 24…) — the values *before* `--scaling` |
| `--px` | 1.00px | values we measured by eye against the already-scaled rendering |

**A hand-measured value `V` in our CSS becomes `calc(V * var(--px))`.** Radix base
numbers use `--u`. Getting these backwards inflates by exactly 1.1x and silently
breaks the anchor — `calc(1400 * var(--px))` is the 1400px container;
`calc(1400 * var(--u))` would be 1540px. Prefer an existing token
(`var(--space-4)`, `var(--radius-2)`) over either unit whenever one fits.

Deliberately **not** scaled: hairline borders, focus rings, `box-shadow`
offsets, pill radii (`999px`), and the `1px` clip on `.nu-wordmark-label` (that
is a visually-hidden trick, not a size). **`rem` values are left alone on
purpose** — `html { font-size }` is fluid, so every `rem` in the app follows for
free, including the `rem` strings `AssetThumbnails.jsx` emits into inline styles.
That root font-size is written additively (`calc(1rem + …)`) so it preserves the
user's configured default at the anchor instead of overwriting it.

That root font-size also scales the **Clover viewer**. Clover's spacing and
type scales are `rem` custom properties (`--clover-space-*`, `--clover-text-*`),
so they follow the fluid root with everything else. Do not scale
`.viewer-panel` / `.viewer-stage` independently of everything else. That grows
the frame while Clover's `px` values (its borders and other details) stay put,
which makes the mismatch worse.

Two accepted consequences: below ~1400px the app is smaller than the old fixed
design (7% at 1280, 14% at 1024), and browser zoom is ~14% less effective, since
zooming shrinks the CSS viewport and pushes the unit toward its floor.

**Typography.** Two faces, split by role in `ui/src/App.css`:
`--default-font-family` (and `--strong-font-family`) is the static **Google Sans**
for body copy; `--heading-font-family` is **Google Sans Flex Variable**, used for
headings only. The reason is the weight axis — the static face ships 400/500/600/700
and stops there, so a heading could not sit heavier than bold. The variable cut
runs 1–1000, which is what the 800-weight page headings (`.page-heading`) depend on.

Import the **`wght`** entrypoint, not `full`: the weight-axis file is ~50KB, while
the all-axes build (which would additionally bring the optical-size axis) is 1.4MB.
The optical-size axis is what a separate "Display" cut would give you, and it is not
worth that much for a heading face. There is no `@fontsource/google-sans-display`
package; this is the closest thing.

`.rt-Heading` carries `letter-spacing: -0.02em` so every heading tracks a little
tighter — the display face is roomier than the text face, so Radix's default
tracking reads loose at heading sizes.

The tokens are declared on `:root, .radix-themes` together. Radix redeclares its scales on `.radix-themes`, so a token defined only on `:root` resolves against the bare document and silently misses the active theme's gray/accent — the same trap that applies to the font-family overrides above it.

## Testing Guidelines
Add tests alongside code under `app/**/__tests__/` with filenames ending in `.test.js`. Run them with `npm test` (Node's native runner). Keep fixtures small under `app/<module>/__fixtures__`.

Tests must not require the AWS SDK: the repo root declares no dependencies, so nothing under `node_modules` resolves there and any module that `require`s `@aws-sdk/*` at load time is untestable locally.

That is the reason for the split in `app/shared/`, and it is worth keeping deliberately:

| SDK-free, unit-tested | Loads the SDK, not testable from the root |
|---|---|
| `space.js`, `collection.js`, `publish.js`, `search.js`, `worksList.js`, `access.js`, `language.js`, `sourceFetch.js`, `av.js`, `hls.js`, `avImport.js`, `imageRequest.js`, `instanceSetup.js` | `manifest.js`, `opensearch.js`, `assetCopy.js`, `avCopy.js` |

Keep `collection.js` free of any `manifest.js` import — `manifest.js` loads the SDK, and the reverse direction would also be a require cycle. `node:crypto` is a core module, so hashing in `publish.js` is fine.

There are **no UI tests**. A frontend change's test plan is the manual verification steps in its PR.

Since the Lambdas cannot be unit-tested, the cheap backend checks worth running before a deploy are:

```
npm test                                   # 235 pure tests
cd app && npx esbuild aws/lambdas/manifest/index.js --bundle \
  --platform=node --target=node22 '--external:@aws-sdk/*' --outfile=/dev/null
cd app/aws && sam validate                # the SAM transform; offline
uvx cfn-lint@latest app/aws/template.yml   # see "Linting" under Search index
```

esbuild resolving the whole graph catches a missing export or a require cycle, and `eslint` in `ui/` has `no-undef` on, which catches a variable that failed to move during a refactor. That config only covers `ui/`; to lint the backend, point `ui/node_modules/.bin/eslint` at `app/` with an inline flat config enabling `no-undef` for CommonJS. Note eslint's `varsIgnorePattern: ^[A-Z_]` means it will **not** flag an unused component or icon import — those have to be found by hand. `npm run build` in `ui/` prerenders the static routes, so it also catches browser-only code reached during a server render.

## Commit & Pull Request Guidelines
Use Conventional Commits (`feat:`, `fix:`, `chore:`, etc.) from the start. Reference related GitHub issues in the PR body. Include manual verification steps (`npm test`, sample render) so reviewers can reproduce. Keep PRs focused; split unrelated work into separate branches.

**Writing a pull request.**

- Keep the title to 50 characters or fewer.
- Open with one short paragraph. Write no other paragraphs.
- Group the changes under section headings.
- Give each change one bullet, short enough not to wrap.
- Be technical where precision needs it. Name IIIF terms exactly: `label`, `summary`, `requiredStatement`, language map.
- Otherwise use plain words, chosen on purpose. Write no generic phrases, such as "various improvements".
- Follow Strunk and White strictly: omit needless words, use the active voice, and prefer the specific to the general.

## Local Customization & Overrides

If you want to customize Claude's behavior, create a `CLAUDE.local.md` file in the root directory. This file is `.gitignored` and will not affect other developers.

