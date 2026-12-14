# Changelog

## 0.1.5

- feat: bump Garmin connector to v1.1.0 [Changelog](https://github.com/dreeveapp/dreeve-garmin-connector/releases)

## 0.1.4

- chore: map every add-on's config dir with `all_app_configs` instead of `all_addon_configs`, which Supervisor 2026.07.1 deprecated and now warns about in the log. The folder stays at `/addon_configs` inside the add-on, so watch-folder auto-detection and a `watch_dir` set by hand keep working unchanged. Requires Supervisor 2026.07.1 or newer; on an older one the add-on no longer shows up in the store

## 0.1.3

- feat: use the Garmin connector's own logo for the add-on icon

## 0.1.2

- fix: respect log level configuration

## 0.1.1

- fix: every start no longer takes Home Assistant 120 seconds to acknowledge (`Timeout while waiting for app ... to start`). `HEALTHCHECK NONE` does not remove a healthcheck — it writes `Test:["NONE"]` into the image config, so Supervisor still sees one and holds the app in state `startup` waiting for a health verdict Docker never emits for a disabled check, until `STARTUP_TIMEOUT` expires. The add-on now ships a liveness healthcheck instead: a TCP connect to the status port, healthy exactly while the sync process is alive and indifferent to the state of the Garmin session — the same signal as the watchdog.

## 0.1.0

- feat: bump Garmin connector to v1.0.0 [Changelog](https://github.com/dreeveapp/dreeve-garmin-connector/releases)
