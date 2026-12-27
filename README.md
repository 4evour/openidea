# Native Windows verification evidence for issue #14271

Debug build of the fix branch (head 31e95c162, pre-rebase build based on 6d0957926), fresh isolated profile, Windows WebView2,
plugin wjsxgd.embedded 0.2.2. Each state clicked the page's `#btn-ports` control and received the app's reply message.

- 01-docked.png — docked, iframe served from openidea-plugin scheme
- 02-float.png — Float, iframe served from http://127.0.0.1:<random port>/<per-view token>/...
- 03-window.png — Window, same
- 04-docked-again.png — Dock Pinned again, iframe back on the scheme, reply received
- verify-fixed-result.json — full run result: ok true, message logs, old token 404 after docking

The temporary GNU toolchain wrapper and test scripts are not committed to the fix branch.
