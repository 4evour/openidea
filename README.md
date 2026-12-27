# Native Windows verification evidence for issue #14271

Final head: 4a17bce14d5efbdc5f78ccd511fa61c61e33794d (the same tree as the verified e3ce40125 except a clippy-only condition collapse in plugin.rs).
Build: Windows debug build of the branch before the clippy-only edit (e3ce40125), fresh isolated profile, WebView2, plugin wjsxgd.embedded 0.2.2.
Each state clicked the page's `#btn-ports` control and received the app's reply message.

- 01-docked.png — docked, iframe served from the openidea-plugin scheme
- 02-float.png — Float, iframe served from http://127.0.0.1:57166/<per-view token>/...
- 03-window.png — Window, same
- 04-docked-again.png — Dock Pinned again, iframe back on the scheme, reply received
- verify-fixed-result.json — full run result: ok true, message logs, old token 404 after docking
- verify-fixed-final.out — console output of the run
- cargo-test-plugin-web-final.log — cargo test -p openidea --lib plugin_web -- --test-threads=1 on final source: 7 passed

The temporary GNU toolchain linker wrapper and test scripts are not committed to the fix branch.
