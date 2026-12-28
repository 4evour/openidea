Windows native verification on `0e1b072c4fced28b5dc2549c69aff32939817651` — passed.

Isolated profile, Windows WebView2 debug build of this head, `wjsxgd.embedded 0.2.2` + the `test.agent-skills` fixture. In each state I clicked the page's `#btn-ports` control and got the app's `{tag:"openidea-view"}` reply from the parent.

| Step | Result | Screenshot |
| --- | --- | --- |
| docked | loaded from `openidea-plugin.localhost`, reply received | [r2-01-docked.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-01-docked.png?raw=true) |
| Float | loaded from `http://127.0.0.1:<port>/<token>/…`, reply received | [r2-02-float.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-02-float.png?raw=true) |
| Float + enable/disable another plugin | `test.agent-skills`: `plugin_list` showed disabled → enabled. A window marker and a visible input value I set before the toggles, plus the loopback URL, were unchanged after both, and the page replied again. | [r2-03-float-after-plugin-toggles.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-03-float-after-plugin-toggles.png?raw=true) |
| Window | loaded from the loopback URL, reply received | [r2-04-window.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-04-window.png?raw=true) |
| Dock Pinned | back on `openidea-plugin.localhost`, reply received; the old Float token returned **404** | [r2-05-docked-again.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-05-docked-again.png?raw=true) |
| same view docked in a second project window (`project-2`) | docked view loaded on the scheme and replied | [r2-06-second-window-docked.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-06-second-window-docked.png?raw=true) |
| after closing `project-2` | the first window's Float token returned 200 before close, after close and after reloading the Float iframe; the page re-initialised and replied after reload | [r2-07-float-after-second-window-closed.png](https://github.com/4evour/openidea/blob/evidence/14271/r2-07-float-after-second-window-closed.png?raw=true) |

Open details: [verify-round2-result.json](https://github.com/4evour/openidea/blob/evidence/14271/verify-round2-result.json) · [verify-round2.out](https://github.com/4evour/openidea/blob/evidence/14271/verify-round2.out)

Also ran on this head: `cargo test -p openidea --lib plugin_web -- --test-threads=1` → 7 passed; `pnpm build` exit 0; `pnpm exec vitest run src/features/plugins/__tests__/detachedWebViews.test.tsx src/features/plugins/__tests__/webViews.test.tsx` → 28 passed.

While checking, the upstream checks on this head show all jobs green except the pre-existing `Cargo deny` failure (base RUSTSEC-2026-0724).
