# Native Windows verification evidence for issue #14271

Final PR head: c388a884f2284f0978cb36f56b0ffbd24412f5bf (upstream PR https://github.com/l0ng-ai/openidea/pull/14372).
The Windows build/run below is from e3ce40125, whose tree is the same except a clippy-only collapse of one condition in `plugin.rs` and one generated trailing blank line in `src/bindings.ts`.

Build: Windows debug build, fresh isolated profile, WebView2, plugin wjsxgd.embedded 0.2.2.
Each state clicked the page's `#btn-ports` control and received the app's reply message.

- 01-docked.png — docked, iframe served from the openidea-plugin scheme
- 02-float.png — Float, iframe served from http://127.0.0.1:<random port>/<per-view token>/...
- 03-window.png — Window, same
- 04-docked-again.png — Dock Pinned again, iframe back on the scheme, reply received
- verify-fixed-result.json — full run result: ok true, message logs, old token 404 after docking
- verify-fixed-final.out — console output of the run
- cargo-test-plugin-web-final.log — `cargo test -p openidea --lib plugin_web -- --test-threads=1` on the final source: 7 passed

The temporary GNU toolchain linker wrapper and test scripts are not committed to the fix branch.
