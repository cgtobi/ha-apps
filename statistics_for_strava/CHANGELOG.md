# Changelog

## 0.5.55

- feat: bump Dreeve to v5.9.6 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- fix: v5.9.6 escapes activity and segment titles in the title links (`UrlTwigExtension`), and the add-on's patched copy of that file still rendered them raw. The copy is resynced, so the fix applies here too.

## 0.5.54

- feat: bump Dreeve to v5.9.5 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.53

- feat: bump Dreeve to v5.9.4 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- fix: when a Dreeve import was already running at startup, the add-on log said "Failed to run app:cron:run-strava-import" instead of saying it skipped the import. v5.9.4 renamed the import lock (`Lock "importData" is already acquired.`) and the add-on still looked for the old name from before v5.2. It now recognises the lock whatever upstream calls it, and the build fails if that message disappears from upstream.
- docs: the AI assistant section notes that `ollama` needs a model with tool calling, around 14B or larger.

## 0.5.52

- fix: the add-on failed to build on Dreeve v5.9.3, because upstream moved `ImageOrientation` to `App\Domain\Media` and our `UrlTwigExtension` override still imported the old location. 0.5.51 never installed; this release carries the same v5.9.3 bump with the override resynced.

## 0.5.51

- feat: bump Dreeve to v5.9.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.50

- feat: Dreeve's errors now show up in the add-on log too, not only in `errors.log`. That file sits under `/data`, which Home Assistant gives you no way to open. Yet the login page points you there when single sign-on fails ("see errors.log for details"), and a "500" error page shows a `Reference:` code that only that file explains. Both now appear in the add-on log as `errors.ERROR: ...` lines, with the same details as the file. A 500 error includes its stack trace, so expect a longer entry when you look one up by its reference.
- fix: DOCS.md now says where a failed single sign-on actually shows up. 0.5.49 sent every failure to the same "OIDC login failed" line, but an identity provider the add-on cannot reach or does not trust (the private-CA case) ends on an error page with a `Reference:` code, and a user not on `oidc_allowed_users` is turned away without any log entry. "Single sign-on (OIDC)" lists the three cases.
- feat: the log warns when `oidc_ca_file` is set while single sign-on is off, instead of ignoring it without a word.
- docs: the add-on's config folder is `/addon_configs/<prefix>_statistics_for_strava`; the prefix is `local` only for a locally installed add-on. DOCS.md named the `local_` folder (and, for the Samba share, a folder without any prefix).

## 0.5.49

- feat: single sign-on now works with an identity provider whose HTTPS certificate is signed by your own certificate authority (new in Dreeve v5.8.1). Put the CA certificate (PEM) into Home Assistant's `ssl` folder and set the new `oidc_ca_file` option to its path, e.g. `/ssl/my-ca.pem`. Until now every sign-in against such a provider failed with a certificate error. The add-on now mounts the `ssl` folder read-only for this. The log confirms the file at startup, or says why it was ignored (wrong path, no certificate in it). See "Identity provider with a private CA" in DOCS.md.
- docs: Authelia needs a claims policy before `oidc_allowed_users` can match by email address, because it leaves `email` out of the ID token by default. DOCS.md has the snippet. Also documented: where the details of a failed sign-in end up.

## 0.5.48

- feat: bump Dreeve to v5.8.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- fix: the add-on starts again on databases that 0.5.46 and 0.5.47 could not upgrade. On some older installs, Dreeve v5.8.0's settings migration failed with `UNIQUE constraint failed: Setting.name` and the add-on kept restarting. v5.8.2 first removes the leftover setting that caused it, so the migration now goes through on the next start. Nothing to do on your side.

## 0.5.47

- feat: sign in to the admin panel with single sign-on through your own OpenID Connect identity provider (new in Dreeve v5.8.0). Set `oidc_issuer_url`, `oidc_client_id`, `oidc_client_secret` and `oidc_allowed_users`; the login page then offers **Sign in with single sign-on** next to the password. It only works on the `8080/tcp` port, not through ingress, because the identity provider needs a fixed callback URL — see "Single sign-on (OIDC)" in DOCS.md. `admin_password` stays required and keeps working alongside it. The log names any of the four options still missing, so a half-filled setup no longer stays off silently.

## 0.5.46

- feat: bump Dreeve to v5.8.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- chore: the overridden `AppShell.php` is resynced with v5.8.0, which replaced the Open Graph tags with a page-metadata renderer and moved the shell template. Without it the add-on does not build on v5.8.0 (the override check catches the stale copy).
- chore: the overridden `flysystem.yaml` and `doctrine.yaml` follow v5.8.0's config cleanup: storages use the bundle's `local:` shorthand (same storages, same folders under `/data`) and three Doctrine options upstream dropped are gone. The build-time override check now accepts either flysystem form.
- note: Dreeve v5.8.0 adds single sign-on (OIDC) for the admin panel. The add-on cannot turn it on yet; that follows in a separate release.

## 0.5.45

Notes for updating from 0.5.40 or older; this version itself changes nothing in the add-on.

- security: 0.5.41 and later carry Dreeve v5.6.2, which ships PHP's fix for a critical remote code execution vulnerability ([php2shell](https://sansec.io/research/php2shell)). Anything older is affected.
- note: the first start after the update recalculates the stream data of every activity in the background (Dreeve v5.6.1). Depending on how many activities you have and your hardware, this takes a few minutes or longer and keeps the CPU busy; some charts and figures are missing or incomplete until it finishes.
- note: Dreeve v5.7.0 removed the AI assistant's command-line chat (`app:ai:agent-chat`). Use the assistant in the web UI, or connect an AI client through the MCP server (`dreeve_mcp_key`, see 0.5.43).

## 0.5.44

- fix: Dreeve's "new version available" popup and sidebar badge (new in v5.7.0) no longer show up. They announce each upstream release as it appears on GitHub and urge you to read its breaking changes before updating, but under Home Assistant you cannot update until a new add-on version carries that release, and Home Assistant announces that one itself. The app also no longer queries the GitHub API for it.

## 0.5.43

- feat: new `dreeve_mcp_key` option opens Dreeve's read-only MCP server (new in v5.7.0) to AI clients such as Claude Code, Claude Desktop or Cursor. The app takes the key from its environment only, so without the option the server could not be turned on at all. Generate the key in the admin panel under Settings → Security → MCP access, paste it into the option, and point the client at `http://<home-assistant-host>:8080/mcp`. Like the `/api/v1` API it needs the `8080/tcp` port; ingress cannot carry it. The key is the only thing guarding it (the admin IP allowlist does not apply) and the port is plain HTTP, so see DOCS.md before exposing it beyond a trusted network. Leave the option empty and nothing changes: every request is rejected.
- feat: the add-on log now says so when an API key and an MCP key are swapped between `dreeve_api_key` and `dreeve_mcp_key`, instead of the generic "does not look like an app-generated key".

## 0.5.42

- feat: bump Dreeve to v5.7.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- chore: the overridden `AppShell.php` is resynced with v5.7.0, which added the app version to the constants the page hands its scripts. Without it the add-on does not build on v5.7.0 (the override check catches the stale copy).

## 0.5.41

- feat: bump Dreeve to v5.6.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- security: v5.6.2 ships PHP's fix for a critical remote code execution vulnerability ([php2shell](https://sansec.io/research/php2shell)). Every earlier add-on version is affected; update.

## 0.5.40

- feat: bump Dreeve to v5.6.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- fix: server errors are now logged, to `errors.log` next to the other logs under `/data/storage/files/logs`. The add-on's logging config predated the error log upstream added in v5.3.2, so a "500" page showed a `Reference:` code that matched nothing anywhere: the error itself was dropped.
- chore: storage config resynced with v5.6.0. The country-boundary asset path moved upstream, and the render-cache version marker storage upstream added in v5.2.1 is now mapped instead of falling back to `/var/www`. No user-visible change.
- fix: the badge embed snippets on the Badges page, and the page's Open Graph link and image, no longer contain Home Assistant's `/api/hassio_ingress/<token>` session path when you open Dreeve from the sidebar. They are built on `app_url` alone now. Before, a copied snippet pointed at a URL that stopped working once the ingress session ended, and never worked from outside Home Assistant.
- chore: `absoluteUrl` resynced with v5.6.0, which moved the same URL building into a helper.

## 0.5.39

- fix: the add-on builds again on Dreeve v5.4.4. 0.5.38 failed to install with "src/Application/IndexPage.php overrides a file the upstream image does not have". v5.4.4 replaced the single-page shell with server-rendered pages, so the add-on's ingress patches moved with it: the base path the app's scripts use (AI assistant, chart click-throughs) is now set in the overridden `AppShell.php`, and the overridden `CacheableRenderer.php` and `UrlTwigExtension.php` are resynced with v5.4.4.
- chore: the direct-port rule that redirected the AI assistant's old background page address to "not found" is removed. That address no longer exists in v5.4.4; every assistant route sits under `/chat`, which stays blocked on `8080/tcp`.

## 0.5.38

- feat: bump Dreeve to v5.4.4 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.37

- fix: the AI workout assistant is now actually off the direct `8080/tcp` port. 0.5.35 blocked `/chat` there, but clicking the profile-menu entry never requests `/chat`: the app loads the page in the background from a separate internal address, and that address was left open. So on the direct port the assistant opened, with your whole chat history, and only a reload (which does request `/chat`) showed the 404. Sending a message already failed there, so no API credits could be spent, but anyone on your network could read past conversations. The entry now opens the app's own "not found" page, the same as a reload. Through Home Assistant ingress nothing changes

## 0.5.36

- chore: map the add-on's own config dir with `app_config` instead of `addon_config`, which Supervisor 2026.07.1 deprecated and now warns about in the log. It is still mounted at `/config`, so the file-import watch folder (`expose_share`) is where it was. Requires Supervisor 2026.07.1 or newer; an older one skips the mapping, and the watch folder then is not shared

## 0.5.35

- feat: new `ai_api_key` option makes Dreeve's AI workout assistant usable. The app takes the key for every cloud provider — Anthropic, OpenAI, Gemini, Mistral, OpenRouter and the rest — from its environment, and the add-on had no way to pass one, so only a self-hosted `ollama` could ever work. Which provider and model to use, and whether the chat shows up at all, stays where it was: the admin panel, under Settings → Integrations. Leave the option empty and nothing changes; a cloud provider then refuses to save, saying the key is empty, instead of accepting the settings and failing on every message you send. See DOCS.md.
- feat: the assistant is served through Home Assistant ingress only, and answers `404` on the direct `8080/tcp` port. Its pages take no login of their own — the app gates `/admin` and `/api/v1`, not these — while its tools read your activities, gear and athlete details, and every message spends your API credits. Ingress puts a Home Assistant login in front of that; the published port puts nothing. The profile menu still lists the entry when you browse that port: it comes from the app, which does not know, so the link lands on the 404 page.

## 0.5.34

- feat: bump Dreeve to v5.4.1 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.33

- feat: bump Dreeve to v5.4.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- feat: updating from an older add-on version no longer leaves you with a broken dashboard. Dreeve v5.4.0 squashed its database migration history and refuses to migrate a database that did not pass through v5.3.3 first — and Home Assistant always updates an add-on straight to the newest version, so that stepping stone cannot be required of you. The add-on now carries v5.3.3's migrations and replays them itself when it finds a database that skipped them; you see a line in the log and nothing else. A database too old even for that (one that predates an earlier squash) stops the update instead: the app is not started, the database is left untouched, and the add-on serves the instructions to get out of it — reinstall the version named there, start it once, update again. Previously that same situation surfaced as a warning ten lines deep in the log while the add-on started anyway against a stale schema, with every page broken and no hint why.
- chore: the migrations the add-on replays are vendored in the repository instead of copied out of the previous upstream image while building. Pulling that image cost ~370MB for 160K of files on every build, a rebuild on your own Home Assistant box included. The build checks they are intact and came from the image the Dockerfile names.
- chore: the two migration ids the check compares against are read out of the image at build time rather than written down in the add-on. Upstream rewrites both whenever it squashes again; a copy here would keep matching the previous squash and wave through exactly the update it exists to catch. The build also fails if the stashed migrations cannot reach the baseline the image asks for, or if they import a class the new image no longer has.

## 0.5.32

- fix: the overridden `UrlTwigExtension.php` is resynced with v5.3.3, which added the `relativeUrlWithRedirectTo` and `redirectUrl` Twig functions and now injects `RequestStack` itself. Without them the admin activity overview and every page carrying an admin edit link fail to render. Under ingress both the link and the `redirectTo` it carries are prefixed with the ingress base path, so returning from an edit lands back inside the session instead of at the Home Assistant host root.

## 0.5.31

- feat: bump Dreeve to v5.3.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.30

- feat: new `admin_allowed_ips` option restricts the admin panel to the addresses you name (IPs or CIDR ranges, comma-separated). Anyone else gets a `404` for `/admin`, so it does not even look like there is a panel to log into. Empty by default, which changes nothing. The rest of the app — dashboard, files, the `/api/v1` endpoints — is not affected, and this is a narrowing of who may try the login, not a replacement for `admin_password`. Home Assistant ingress keeps working whatever you list; the add-on always allows the supervisor network on top of your entries, because the check applies to ingress requests too. A malformed entry is refused at startup with the reason in the log, and the restriction is left off rather than making the panel unreachable. Note that `trust_forwarded_headers: true` on a LAN-reachable port undermines this — see DOCS.md.

## 0.5.29

- docs: the `.uploads` staging directory that shows up in the watch folder, and Dreeve's refusal of multi-sport FIT files, are both documented — neither is a fault of the add-on or the connectors. Every bump entry's changelog link now points at the upstream releases page. Those links had gone stale twice over — first when the project was renamed from Statistics for Strava, then when upstream moved to a new documentation site — and none of them landed on release notes any more.

## 0.5.28

- fix: a client on your network could tell the add-on how to build its URLs, if you expose the `8080/tcp` port. Ingress and that port are now served by two separate listeners: the ingress one is reachable only by the Home Assistant supervisor, the published one never accepts ingress headers at all. Previously both shared a port and the add-on told them apart by a request header — which a client could simply send, choosing its own base path, or spoofing `X-Forwarded-Host` so the admin login redirected to a host of its choosing. Ingress users need do nothing; the Web UI stays on port 8080.
- feat: new `trust_forwarded_headers` option, off by default. **If you reach the add-on through your own reverse proxy on `8080/tcp`, turn this on after upgrading** — otherwise the app no longer sees the original scheme and host, and redirects (the admin login among them) come back as `http://` pointing at the add-on's internal host. Everyone else should leave it off. See DOCS.md.

## 0.5.27

- feat: bump Dreeve to v5.3.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)
- fix: pages render after the v5.3.0 bump. Dreeve moved its `/api` controllers to `/api/internal`, and the add-on's overridden `IndexPage.php` still imported `App\Controller\Api\ApiFragmentRequestHandler`, which no longer exists — a fatal on every page render.
- fix: the overridden `UrlTwigExtension.php` is resynced with v5.3.0, which added the `fragmentDataUrl`, `fragmentPartialUrl` and `activityFragmentPath` Twig functions. Without them the dashboard, activity, segment, heatmap and rewind templates fail to render. The two fragment URLs are built by Symfony's URL generator, which already applies the ingress prefix, and the add-on's prefixing skips a URL that already carries it — so they are prefixed exactly once.
- chore: the build-time override check now also verifies that every `App\...` class an overridden file imports still exists in the upstream image. The stale import above was invisible to the existing checks, because a `use` line is not a quoted literal.
- feat: new `dreeve_api_key` option enables the `/api/v1` HTTP API v5.3.0 added (activity upload, for GadgetBridge and similar clients). Left empty — the default — the API rejects every request. It is not reachable through ingress; it needs the `8080/tcp` port exposed. See DOCS.md.
- chore: the web server now caps how long a request body may take to arrive (60s), matching upstream's Caddyfile change for the new upload endpoint.
- chore: the add-on no longer overrides upstream's `framework.yaml`. The two settings it existed for — trusting the ingress proxy and its `X-Forwarded-Prefix` header — moved into an add-on-owned `config/packages/zz-ha-ingress.yaml`, which shadows no upstream file and so cannot go stale. This is the file whose drift broke startup in 0.5.21; upstream now also drives its own copy from a `TRUSTED_PROXIES` env var, which we would have had to keep re-merging on every bump. Startup logs the effective trusted-header list, so the one thing the new file does depend on — loading after upstream's — is checked rather than assumed.

## 0.5.26

- fix: no more flash of a giant logo on a full page load (returning to the app from the admin panel, for example). Upstream marks everything outside `/files/` as `no-store`, so the browser refetched the ~176kB stylesheet before it could style anything and painted the unstyled page meanwhile. Everything under `/css`, `/js` and `/libraries` is version-stamped, so the add-on now lets the browser cache it for a day; an upstream bump changes the stamp and busts the cache.
- fix: `/manifest.json` is served again instead of returning 404. The add-on's web server config still served it as a static file from a pre-v5 layout, where it no longer exists — it is a rendered route now.

## 0.5.25

- fix: pages render again. Two overridden upstream files were stale copies, and our copies win over the image's: `IndexPage.php` predated the `window.dreeve.pageFragment` constants Dreeve v5.2.3 added, so the SPA router threw while building every content URL and left only the menu on screen; `UrlTwigExtension.php` predated the `filteredUrl` Twig function, which several page templates call. Both resynced against v5.2.3.
- chore: the image build now compares every overridden PHP file against the upstream file it shadows and fails when our copy has dropped something upstream added, so a stale override cannot silently ship again.

## 0.5.24

- fix: the add-on builds again. Dreeve v5.2.3 base-path-proofs the chart drill-down routes itself, so the build-time patch of `app.min.js` no longer found its target and failed the build by design. Patch removed; the upstream fix is equivalent.

## 0.5.23

- feat: bump Dreeve to v5.2.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.22

- feat: bump Dreeve to v5.2.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.21

- fix: the add-on starts again. Its patched copy of `framework.yaml` still named the asset version strategy `UuidAssetVersioningStrategy`, which Dreeve v5.2.1 ships as `AssetVersioningStrategy`. The missing class broke Symfony container compilation for every `bin/console` call, so startup died while hashing `admin_password`.
- chore: startup now logs what `security:hash-password` actually reported when hashing fails (with the password masked), instead of only "Could not hash admin_password".
- chore: the image build fails when an overridden config file names a class the upstream image does not have, so this class of stale override is caught at build time.

## 0.5.20

- feat: bump Dreeve to v5.2.1 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.19

- fix: activity and segment title links open again. Dreeve v5.2.0 moved those modals from `activity/<id>.html` to `api/fragment/page/activity/<id>`, but the add-on ships a patched copy of `UrlTwigExtension` that still emitted the old `.html` URLs, which no longer exist. Links built inline by templates (photos, rewind, month, best efforts) were unaffected, which is why only the title links were dead.
- fix: the admin panel's "Return to app" link lands on the dashboard instead of an empty page. It points at the app root, and under ingress the SPA router could not recognise that root as the app base, so it kept the whole `/api/hassio_ingress/<token>` prefix as the route, matched no nav link and rendered nothing. The base path is now taken from the request (`X-Forwarded-Prefix`) instead of `APP_URL`, so upstream's own root→dashboard handling applies.
- fix: per-page JavaScript works under ingress again — the heatmap, photo gallery and milestone maps load. The page name is derived by stripping the base path off the route; with the base path unknown it came out as `api-hassio_ingress-<token>-heatmap` and no page module matched.
- fix: country geography storage pointed at the wrong directory after the v5.2.0 bump. The add-on's `flysystem.yaml` is now resynced with upstream's storage keys (the removed build storages dropped, `countries-geography.storage` added).
- fix: chart drill-downs ("show these activities") navigate correctly behind a base path; the two hardcoded router targets in the bundle are patched at image build.
- fix: render caches are keyed per base path, so a page rendered during one ingress session can no longer be served to another with that session's expired token embedded in every link.
- chore: drop the machinery that post-processed pre-built HTML — the ingress rewrite loop and its 30s timer, the build-output pruning, the ingress API shim, and the Caddy handlers that served `/data/build/html`. v5.2.0 renders everything on request, so none of it had anything left to act on.

## 0.5.18

- feat: bump Dreeve to v5.2.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.17

- feat: bump Dreeve to v5.1.5 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.16

- feat: bump Dreeve to v5.1.4 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.15

- fix: admin panel's "Back to app" links no longer leave the add-on

## 0.5.14

- feat: bump Dreeve to v5.1.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.13

- feat: bump Dreeve to v5.1.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.12

- feat: bump Dreeve to v5.1.1 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.11

- docs: document Polar Flow import, which is provided by the separate **Dreeve Polar Connector** add-on in this repository. The import-from-a-provider section now covers both connectors: each needs `import_mode: files` and `expose_share: true` here, and several connectors may run side by side because they all deliver into the same watch folder. No functional change to this add-on.

## 0.5.10

- docs: document Garmin Connect import, which is provided by the separate **Dreeve Garmin Connector** add-on in this repository. It downloads Garmin activities as `.fit` files into this add-on's watch folder, so it needs `import_mode: files` and `expose_share: true` here; `stravaApi` and `files` remain mutually exclusive, so Strava API import cannot run at the same time. No functional change to this add-on.

## 0.5.9

- feat: bump Dreeve to v5.1.0 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.8

- fix: navigating away from a depth-2 page (e.g. Gear → Maintenance or Recording devices) no longer lands on an invalid URL such as `/gear/dashboard`. The SPA router pushes its route verbatim into `history.pushState` and fetches `<route>.html`, and the ingress shim rewrote in-app paths to document-relative `./x`, which resolve against the current page's directory — correct only at depth 1. On a depth-2 route `./dashboard` became `/gear/dashboard` (blank page, 404 content fetch). The shim now re-anchors in-app routes/paths to a root-absolute app base (the ingress prefix, or empty on direct `:8080` access), which is depth-independent, and patches `history.pushState`/`replaceState` so the address bar stays correct on any page.

## 0.5.7

- feat: bump Dreeve to v5.0.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.6

- feat: bump Dreeve to v5.0.1 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.5.5

- fix: activity files with an uppercase extension (e.g. Garmin's `*.FIT`) are now imported. Upstream rebuilds the filename with a lowercased extension when reading and deleting, so an uppercase-extension file was listed by the importer but could never be read (`Unable to read file from location: watch/<file>.fit` / `Failed to open stream: No such file`) and never deleted — aborting every 5-minute import indefinitely. The add-on now lowercases `fit`/`tcx`/`gpx` extensions in the watch directory before the importer runs.

## 0.5.4

- fix: the file-import watch directory is now always a persisted path, so admin-panel uploads work without needing SMB. Previously the watch dir only existed when `expose_share` was enabled; with it off, admin uploads were written to the container's ephemeral filesystem (`/var/www/watch`) and were lost on restart/rebuild and could fail to import (`Unable to read ... watch/<file>`). It now resolves to `/data/watch` (persisted) by default, or `/config/watch` (also reachable over SMB/CIFS) when `expose_share` is on.

## 0.5.3

- fix: in files mode the add-on no longer imports on startup — it only rebuilds the dashboard, leaving all file imports to the daemon. This forces a fresh build on every restart and prevents the startup import from racing the daemon over the shared watch directory (which could delete a file mid-read: `Unable to read ... watch/<file>: No such file`). Strava-API mode still imports and builds on startup.

## 0.5.2

- fix: make `admin_password` a required option so Home Assistant flags it in the Configuration UI before start, instead of the add-on crash-looping with the requirement only visible in the log

## 0.5.1

- fix: default `app_url` to `http://localhost:8080` (with a warning) instead of failing to start when it is empty — the add-on now boots out of the box after an upgrade; set a real URL for direct access or Strava webhooks

## 0.5.0

- feat: migrate to Dreeve v5.0.0 (upstream rebrand from Statistics for Strava)
  - base image → `ghcr.io/dreeveapp/dreeve:v5.0.0`; add-on and Docker image labels renamed to Dreeve
  - configuration now lives in the app's built-in admin panel (`/admin`) and its database; add-on options reduced to env-shaped keys (`import_mode`, `strava_*`, `tz`, `app_url`, `admin_username`, `admin_password`, `expose_share`, `caddy_log_level`); `app_config_yaml` and the old granular options removed
  - inject the required v5 environment (`APP_URL`, `APP_SECRET`, `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH`, `IMPORT_MODE`); `APP_SECRET` is generated and persisted once (mode 600), `admin_password` is hashed at startup; env is propagated to services via `start.sh` since the v5 image no longer ships s6-overlay
  - first start seeds an existing `config.yaml` into the database, then it is ignored
  - database renamed to the v5 default `dreeve.db`; an existing `strava.db` (with its WAL/SHM sidecars) is renamed once on startup, keeping all data
  - reconcile runs `app:db:migrate` and the v5 combined `app:cron:run-file-import` / `app:cron:run-strava-import --import --build`
  - admin panel works under Home Assistant ingress: Caddy maps `X-Ingress-Path` to `X-Forwarded-Prefix` (stripping any client-supplied value), the app trusts the ingress proxy so redirects/router/asset URLs carry the base path, and `ConditionalRedirectGate` no longer self-redirect-loops under a base path
  - resync overridden package config (flysystem storage keys, doctrine `Money` mapping) and drop the obsolete `AppConfig.php` override; the health check and startup preflight no longer require `config.yaml`
  - docs and English/German option translations rewritten for the v5 model

## 0.4.98

- chore: groundwork for v4.8.8 file import (watch dir + `addon_config:rw` mount). Config options (`import_mode`, `expose_share`) are not exposed in the UI yet — feature not ready for use

## 0.4.97

- feat: support v4.8.8 file import mode (`import_mode: files`) for `.fit`/`.tcx`/`.gpx` activity files
- feat: add `expose_share` option to expose the file-import watch dir over SMB/CIFS via the mapped add-on config dir (`addon_config:rw`, scoped to this add-on only)
- feat: make Strava credentials optional; required only in `stravaApi` import mode

## 0.4.96

- fix: resync overridden AppConfig.php with v4.8.8 (new $importMode init param) to stop the daemon crash loop

## 0.4.95

- fix: clear upstream entrypoint so boot no longer crashes on the v4.8.8 migrate.lock flock
- fix: run migrations via app:db:migrate so the v4.8.8 migration squash upgrades existing databases cleanly

## 0.4.94

- feat: bump Statistics for Strava to v4.8.8 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.93

- fix: stop web/daemon racing on the config symlink

## 0.4.92

- fix: log in local time instead of UTC

## 0.4.91

- fix: start web before background import so watchdog stays green

## 0.4.90

- fix: prune orphan build files and gate rebuild per boot

## 0.4.89

- fix: render heatmap map under ingress

## 0.4.88

- fix: align flysystem storage keys with upstream

## 0.4.87

- chore: reduce log spam

## 0.4.86

- refactor: drop dead heatmap self-heal/fallback-mount/auto-reload and nav-interception code from the ingress shim (the Leaflet fallback relied on a global `window.L` that upstream never sets); base-path seeding makes routing correct at the source

## 0.4.85

- fix: seed the ingress base path into upstream's runtime config (`statisticsForStrava.appUrl.basePath`) before `app.min.js` boots, so SPA router page-name dispatch (`page === 'heatmap'`) matches on direct load/reload under ingress and the heatmap mounts without a manual reload

## 0.4.84

- fix: drop deprecated `armv7` arch (no upstream armv7 image is built)

## 0.4.83

- feat: bump Statistics for Strava to v4.8.7 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.82

- feat: bump Statistics for Strava to v4.8.5 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.81

- feat: bump Statistics for Strava to v4.8.4 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.80

- feat: bump Statistics for Strava to v4.8.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.79

- feat: bump Statistics for Strava to v4.8.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.78

- fix: prevent unnecessary rewrites

## 0.4.77

- chore: add logging

## 0.4.76

- fix: update ingress asset patches

## 0.4.75

- feat: bump Statistics for Strava to v4.8.1 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.74

- feat: bump Statistics for Strava to v4.7.12 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.73

- feat: bump Statistics for Strava to v4.7.11 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.72

- feat: bump Statistics for Strava to v4.7.10 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.71

- feat: migrate to Home Assistant BuildKit model

## 0.4.70

- feat: bump Statistics for Strava to v4.7.9 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.69

- feat: bump Statistics for Strava to v4.7.8 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.68

- fix: test fix for issue 1993 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.67

- feat: bump Statistics for Strava to v4.7.7 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.66

- feat: bump Statistics for Strava to v4.7.6 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.65

- feat: bump Statistics for Strava to v4.7.5 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.64

- feat: bump Statistics for Strava to v4.7.4 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.4.62

- fix: stop installing heatmap history/click navigation hooks; keep only render-heal/fallback logic so landing route behavior remains upstream-driven

## 0.4.61

- fix: add heatmap fallback renderer in ingress shim that mounts Leaflet directly from `data-leaflet-routes` when upstream heatmap init leaves `#heatmap` empty (routes data + Leaflet available but no mount)

## 0.4.60

- fix: add guarded timeout-based one-time auto-reload on heatmap routes when Leaflet/data are present but `#heatmap` remains unmounted, matching the observed manual-reload recovery path in both direct and ingress mode

## 0.4.59

- fix: add guarded one-time ingress reload fallback for `/heatmap` when mount retries are exhausted and the map container is still not rendered, addressing intermittent `renderContent` network failures under ingress

## 0.4.58

- fix: broaden ingress heatmap click fallback detection to match non-anchor nav elements by text and common route/nav attributes containing `heatmap`

## 0.4.57

- fix: add ingress-only heatmap click fallback for non-anchor nav items (label `Heatmap`) to force `./heatmap` navigation when UI clicks do not trigger any route change

## 0.4.56

- fix: add minimal ingress-only History API remap for heatmap navigation (`/heatmap` -> `./heatmap`) so router-driven menu clicks without anchor links stay under ingress base path

## 0.4.55

- fix: remove invasive ingress heatmap history/click interception (which could cause flicker/overlay behavior) and replace with safe DOM anchor rewrite for heatmap links (`/heatmap` -> `./heatmap`)

## 0.4.54

- fix: change ingress heatmap navigation remap from `./dashboard#/heatmap` to `./heatmap` to avoid dashboard-overlay flicker/regression while keeping ingress-prefixed navigation
- fix: clear direct heatmap reload guard when map mounts so one-time auto-reload recovery can trigger again on subsequent blank first-load cases

## 0.4.53

- fix: broaden ingress-context detection in runtime shim (HA `/app/...`, slug paths, and non-`:8080` contexts) so heatmap navigation rewriting is actually active under Home Assistant ingress
- fix: run heatmap mount-heal retries even when `#heatmap` is not yet present on first navigation, improving first-load recovery without manual refresh

## 0.4.52

- fix: revert 0.4.51 heatmap server-side routing/link rewrites (`/heatmap` Caddy redirect and generated `href` remap) because they caused ingress regressions

## 0.4.51

- fix: add exact Caddy redirect for `/heatmap` -> `./dashboard#/heatmap` so first-load heatmap uses the SPA route initialization path (without broad deep-link redirects)
- fix: rewrite generated `/heatmap` nav links during reconcile to `./dashboard#/heatmap` for ingress-safe and direct-safe heatmap navigation

## 0.4.50

- fix: add ingress-only heatmap navigation shim to map `/heatmap` links/history updates to `./dashboard#/heatmap`, preventing ingress fallback-to-landing on heatmap navigation
- fix: add guarded direct-mode fallback reload for `/heatmap` when map container stays unmounted after bounded retries, matching observed manual-reload recovery

## 0.4.49

- fix: revert heatmap entry redirect (`/heatmap` -> `./dashboard#/heatmap`) due direct-mode regression/overlay; keep only non-navigational heatmap mount retries

## 0.4.48

- fix: normalize direct `/heatmap` entry to `./dashboard#/heatmap` in the ingress runtime shim so heatmap route initialization is consistent on first load (direct + ingress)

## 0.4.47

- fix: replace heatmap fallback navigation/reload with bounded in-place route lifecycle retries in ingress shim, preventing ingress resets while improving first-load heatmap mount reliability

## 0.4.46

- fix: replace heatmap one-time hard-reload workaround with a route-lifecycle mount heal (hashchange/popstate nudge + mutation observer) so first-load heatmap initialization is retried without full page reload

## 0.4.45

- fix: add guarded one-time heatmap self-heal reload in ingress shim when heatmap container remains empty after navigation, to recover from intermittent first-load mount race

## 0.4.44

- fix: remove Caddy SPA deep-link redirect block to restore upstream path-based page mounting (notably `/heatmap`) and avoid forcing hash-route redirects that break heatmap initialization

## 0.4.43

- chore: add UTC timestamps to remaining startup/service logs (`start.sh`, `00-init`, `sfs-startup-preflight.sh`, `services.d/web/run`, `services.d/daemon/run`) for consistent log chronology

## 0.4.42

- fix: narrow Caddy SPA deep-link redirects to top-level routes only (`/heatmap`, `/month`, `/activity`, `/segment`) so modal/detail HTML fetches like `/activity/*.html`, `/segment/*.html`, and `/month/*.html` are no longer intercepted

## 0.4.41

- fix: remove history/anchor navigation interception from ingress shim (keep only request normalization) to avoid regressions on direct hash-routed pages such as `/dashboard#/heatmap`

## 0.4.40

- fix: add reconcile `rewrite-only` mode and a background ingress rewrite loop in `start.sh` so cron-triggered rebuilds keep ingress-safe paths applied after daemon updates files

## 0.4.39

- fix: add Caddy SPA deep-link redirects for `/heatmap`, `/month/...`, `/activity/...`, and `/segment/...` to `./dashboard#...` so direct path navigation works under ingress and mounts the expected view

## 0.4.38

- fix: extend ingress runtime shim to normalize client-side navigation URLs (`history.pushState`, `history.replaceState`, and root-absolute anchor hrefs) so page routes like `/heatmap` and `/month/...` stay under ingress prefix

## 0.4.37

- fix: handle upstream mutex contention (`Lock "importDataOrBuildApp" is already acquired`) gracefully during reconcile by treating it as a skipped/deferred run for `app:strava:import-data` and `app:strava:build-files` instead of a hard failure

## 0.4.36

- fix: run ingress path rewrites even when `app:strava:build-files` fails, so existing generated HTML/JS still get ingress-safe relative asset/API paths

## 0.4.35

- chore: add UTC ISO-8601 timestamps to reconcile log lines (`[reconcile]`, `WARN`, `FATAL`) for easier startup-sequence diagnostics

## 0.4.34

- fix: remove aggressive reconcile API token rewrites from generated files and rely on runtime ingress shim + generic href/src/action normalization; keeps upstream `relativeUrl('api/...')` output intact

## 0.4.33

- fix: make ingress runtime shim normalize generic root-absolute in-app requests (`/...`) to relative (`./...`) while preserving `/api/hassio_ingress/...`, fixing remaining route 404s like `/month/...`

## 0.4.32

- fix: normalize root-absolute heatmap routes (`/heatmap/...` and same-origin absolute forms) in ingress runtime shim to keep heatmap requests under ingress prefix

## 0.4.1

- chore: improve reconcile logging when `app:strava:build-files` fails (include exit code, first/last 40 log lines, and persist full log to `/data/runtime/sfs-build-files.last.log`)

## 0.4.0

- feat: enable Home Assistant Ingress (`ingress: true`, `ingress_port: 8080`, `ingress_stream: true`) for proxied UI and SSE support
- change: allow startup with placeholder `general.appUrl` for ingress-only setups; keep warning for direct/public URL use cases
- docs: document ingress-first access model and webhook/public URL constraint

## 0.3.52

- docs: provide default config template

## 0.3.51

- fix: export Strava credentials in reconcile

## 0.3.50

- feat: add configurable `reconcile_run_import` add-on option (default `true`) to control startup import during reconcile
- feat: run import command before `app:strava:build-files` during reconcile with command auto-detection and diagnostics

## 0.3.49

- fix: enable cron and provide a sane default

## 0.3.48

- feat: bump Statistics for Strava to v4.7.3 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.3.47

- feat: bump Statistics for Strava to v4.7.2 [Changelog](https://github.com/dreeveapp/dreeve/releases)

## 0.3.46

- feat: add `strava_challenge_history_html` option to import manual challenge/trophy history
- feat: write challenge history HTML to `/data/storage/files/strava-challenge-history.html` during reconcile
- fix: create `/var/www/storage -> /data/storage` symlink for upstream challenge import path compatibility
- feat: add preflight visibility for challenge-history import readiness

## 0.3.45

- fix: run Doctrine migrations before `app:strava:build-files` during reconcile to avoid missing `KeyValue` table on fresh installs

## 0.3.44

- feat: add startup preflight logging for common 404 causes (config/build/runtime readiness)

## 0.3.43

- feat: add German translations in `translations/de.yaml`

## 0.3.42

- feat: add English translations for add-on configuration options and network label

## 0.3.41

- feat: log start/success messages when running `app:strava:build-files` during reconcile

## 0.3.40

- feat: expose `general.appUrl` via new add-on option `general_app_url`

## 0.3.39

- fix: run `app:strava:build-files` on every config reconcile invocation (not only on config hash changes)

## 0.3.38

- feat: add UI overrides for selected `general`, `appearance`, and `import` configuration keys
- feat: run `app:strava:build-files` automatically after reconciled config changes

## 0.3.36

- feat: add UI options to override `importDataAndBuildApp` cron schedule and enabled state
- feat: render reconciled config from options before validation/write

## 0.3.35

- fix: keep daemon alive with auto-restart loop and restore startup compatibility
- fix: export Strava env vars from `/data/options.json` for cron/import subprocesses

## 0.3.34

- feat: provide daemon sample config

## 0.3.33

- fix: ensure config propagation

## 0.3.32

- fix: harden startup validation and health grace semantics
- fix: replace synthetic heartbeat with daemon PID readiness check

## 0.3.31

- feat: pin base image to statistics-for-strava v4.7.1

## 0.3.30

- fix: Caddy static routing for manifest and assets

## 0.3.29

- feat: add runtime preflight loader and watchdog health endpoint

## 0.3.28

- feat: harden startup option validation and make forced config regen one-shot

## 0.3.27

- docs: added same privacy note

## 0.3.26

- feat: remove legacy startup scripts and align docs with current direct-port config behavior

## 0.3.25

- fix: clean up
- fix: clean up unused config
- fix: remove unused config

## 0.3.24

- feat: make web ui port configurable

## 0.3.23

- fix: harden startup config handling and centralize bootstrap in cont-init

## 0.3.22

- feat: make config yaml editable

## 0.3.21

- feat: persist db and served files

## 0.3.20

- feat: initial setup
