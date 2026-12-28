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

## Round 2 — maintainer head 0e1b072c4fced28b5dc2549c69aff32939817651 (2026-12-28)

Fresh isolated profile, Windows WebView2 debug build of this head, wjsxgd.embedded 0.2.2 plus the `test.agent-skills` fixture installed as the other plugin.

- r2-01-docked.png — docked after a Refresh ports reply
- r2-02-float.png — Float after a reply
- r2-03-float-after-plugin-toggles.png — Float after disabling then re-enabling `test.agent-skills`: same page marker, input value and loopback URL
- r2-04-window.png — Window after a reply
- r2-05-docked-again.png — Dock Pinned after a reply
- r2-06-second-window-docked.png — the same view docked in the second project window (project-2)
- r2-07-float-after-second-window-closed.png — first window's Float page reloaded from its URL and replied after the second window was closed
- verify-round2-result.json / verify-round2.out — full run result (ok true)

Checks: every state and scenario got a `{tag:"openidea-view"}` reply from the parent; old Float token 404 after Dock Pinned; scenario A state `r2-state-…` + `r2-state-kept` preserved across disable and enable; scenario B Float token returned 200 before close, after close and after reload. `pnpm build` exit 0 and the two affected vitest files 28 passed on this head.
`cargo test -p openidea --lib plugin_web -- --test-threads=1` on this head: 7 passed (r2-cargo-test-plugin-web.log). PR comment: r2-pr-comment.md.
