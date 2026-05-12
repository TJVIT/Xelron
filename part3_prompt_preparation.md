# Part 3: Prompt Preparation

## Selected PR: beetbox/beets — PR #3877 (Web `readonly` Configuration Option)

---

## 3.1.1 Repository Context

Beets is a command-line music library manager written entirely in Python. Its main job is helping people organize large local music collections by importing audio files, correcting and enriching their metadata tags using sources like MusicBrainz, and keeping everything in a local SQLite database. Once a library is set up, beets lets you query, move, rename, and transform your files using a flexible query language and a rich set of built-in commands.

What makes beets especially powerful is its plugin system. Almost every non-core capability — fetching album art, transcoding files, exporting playlists, serving a web interface — is implemented as an optional plugin that hooks into beets' internal event system. Plugins subscribe to events like "item imported" or "database updated" and can also add new CLI subcommands.

The web plugin is one of these optional plugins. It starts a small HTTP server (backed by Flask) that exposes the beets library as a JSON REST API. This lets browser-based frontends, mobile apps, and third-party scripts browse and search the music collection remotely. The API supports reading track and album data via GET requests, and historically also supported modifying or deleting records via PATCH and DELETE requests.

The intended users of beets span a wide range: casual music fans who want better-organized files, power users who script complex library transformations, and developers who build their own frontends on top of the beets web API. The web plugin specifically targets anyone who wants to interact with their beets library from a browser or a networked device rather than the command line.

---

## 3.1.2 Pull Request Description

PR #3877 addresses a security concern with the beets web plugin's default behavior. Before this change, the web plugin's REST API accepted all HTTP methods including DELETE (to remove library records) and PATCH (to modify them) with no restrictions. If a user ran the beets web server in an environment where it was reachable by other machines on the network — a common scenario with Docker port forwarding or home network setups — any client could silently delete or corrupt library records without any authentication being required.

The PR introduces a single new configuration key called `readonly` in the web plugin's configuration block. When `readonly` is set to `true` (which becomes the new default), the server only serves GET requests; any attempt to call a DELETE or PATCH endpoint receives an HTTP error response instead. When `readonly` is explicitly set to `false`, the old behavior is preserved and write operations work normally.

Before this change, write operations were always enabled and there was no way to disable them short of using a firewall. After this change, write operations are disabled by default and must be consciously re-enabled by the user. This means existing users who relied on DELETE or PATCH will have their workflows broken on upgrade until they add `readonly: no` to the `web:` section of their beets config file. This regression was considered acceptable by the maintainers because the safety benefit of a safe default outweighs the inconvenience of a one-line config fix.

---

## 3.1.3 Acceptance Criteria

✓ When `readonly` is not present in the web plugin config, the server must default to readonly mode and reject DELETE and PATCH requests with an appropriate HTTP error code (405 Method Not Allowed or 403 Forbidden).

✓ When `readonly: no` is set in the web plugin config, the server must accept DELETE and PATCH requests and process them exactly as it did before this PR — existing behavior is fully preserved for opted-in users.

✓ When `readonly: yes` is set explicitly in the web plugin config, behavior must be identical to the default (no config present) — the explicit true value and the implicit default must produce the same result.

✓ GET requests must work correctly in both readonly and write-enabled modes — readonly mode must not block or degrade read operations in any way.

✓ The implementation must read the `readonly` setting through beets' standard configuration mechanism (`self.config['readonly'].get(bool)`) so that the option is visible to users in config dumps and follows normal config override rules (e.g., command-line flags or environment overrides if applicable).

✓ Documentation in `docs/plugins/web.rst` must be updated to describe the new `readonly` option, its default value, and the steps needed to re-enable write access.

✓ Tests must cover at minimum: DELETE in readonly mode (should fail), DELETE in write mode (should succeed), PATCH in readonly mode (should fail), PATCH in write mode (should succeed), GET in both modes (should always succeed).

---

## 3.1.4 Edge Cases

**Edge Case 1 — No config file / bare plugin invocation.** A user enables the web plugin by adding `web:` to their beets config but provides no sub-keys. The plugin must correctly apply the `readonly: true` default and not raise a KeyError or AttributeError when reading the missing key. The beets config system's `.get(bool)` with a default value should handle this, but it must be explicitly tested.

**Edge Case 2 — Flask app config vs. beets config timing.** The Flask app is created when the plugin registers itself, but beets config is loaded at startup before the Flask server starts accepting requests. If the `readonly` flag is read at request time rather than at startup time, there is a risk that config-file-based overrides might not be picked up correctly (or the reverse: an early-read value is stale). The implementation must ensure the flag is read and stored in `app.config` during plugin setup, not lazily at request time, so its value is stable for the server's lifetime.

**Edge Case 3 — Concurrent requests to write endpoints during a reload or restart.** If a user changes `readonly` from `false` to `true` in their config and restarts beets, any in-flight DELETE or PATCH requests from a client that was connected before the restart must not partially complete. Since beets' web server is single-process and typically single-threaded (Flask dev server), this is low risk, but it should be verified that the flag is checked at the start of each request handler so that a mid-operation config change does not leave data in an inconsistent state.

**Edge Case 4 — Case sensitivity and truthy values in config.** Beets YAML config might be provided with values like `readonly: True`, `readonly: true`, `readonly: 1`, or `readonly: yes`. The config system's boolean parsing should handle all of these, but this is worth confirming in tests to avoid surprising behavior for users who write their YAML differently.

---

## 3.1.5 Initial Prompt

You are implementing a change to the **beets** music library manager (https://github.com/beetbox/beets), a Python CLI application with a plugin-based architecture.

**Repository context:** Beets uses a plugin system where each plugin is a Python class in `beetsplug/`. Plugins inherit from `BeetsPlugin` and configure themselves using `self.config`, which reads from the user's YAML config file. The web plugin (`beetsplug/web.py`) starts a Flask HTTP server that exposes the beets library as a REST API. It currently supports GET, DELETE, and PATCH endpoints.

**What you need to implement (PR #3877):**

Add a `readonly` boolean configuration option to the web plugin. The requirements are:

1. **Default behavior change:** `readonly` defaults to `True`. When readonly is active, any incoming DELETE or PATCH request must be rejected immediately with an HTTP 405 Method Not Allowed response. GET requests must continue to work normally.

2. **Opt-in write access:** When the user explicitly sets `readonly: no` (or `false`) in the `web:` section of their beets config, DELETE and PATCH endpoints must function exactly as they did before this change.

3. **Configuration reading:** Use beets' standard config mechanism. In the plugin's `__init__` or `commands()` setup, read the value via `self.config['readonly'].get(bool)` with a default of `True`. Store the result in Flask's app config (`app.config['READONLY']`) so it is accessible inside request handlers.

4. **Request handler guards:** At the top of every handler function that processes DELETE or PATCH requests, check `app.config['READONLY']`. If it is `True`, return a 405 response immediately before executing any library mutation code.

**Files to modify:**
- `beetsplug/web.py` — Main implementation
- `docs/plugins/web.rst` — Document the new option (name, type, default, behavior)
- `test/test_web.py` — Add tests

**Acceptance criteria to satisfy:**
- Default (no config): DELETE and PATCH return 405; GET returns 200.
- `readonly: no`: DELETE and PATCH succeed as before; GET returns 200.
- `readonly: yes`: Same as default; DELETE and PATCH return 405.
- The `readonly` key must be read through `self.config` so it respects the standard beets config hierarchy.

**Edge cases to handle:**
- User has `web:` in config but no `readonly` sub-key — must apply the default gracefully without raising an exception.
- Config values `true`, `True`, `yes`, `1` must all be treated as enabling readonly mode; `false`, `False`, `no`, `0` must enable write mode.
- The flag must be evaluated at server setup time and stored stably — do not re-read from the YAML file on every request.

**Testing requirements:**
Write pytest test cases in `test/test_web.py` that:
1. Test a DELETE endpoint with the default config (readonly=True) — expect HTTP 405.
2. Test a DELETE endpoint with `readonly: False` explicitly set — expect HTTP 200 or 204.
3. Test a PATCH endpoint with the default config — expect HTTP 405.
4. Test a PATCH endpoint with `readonly: False` — expect the update to succeed.
5. Test that GET requests work in both readonly and write-enabled configurations.

Use the existing test infrastructure in `test/test_web.py` to set up a test Flask client and beets config for each test.
