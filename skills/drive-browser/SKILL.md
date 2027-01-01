---
name: drive-browser
description: Close every browser you open, before you reply. How to drive an agent browser through a Playwright-style MCP (navigate, snapshot, act by ref); for local browsers, reuse what's open and never launch extras. Use for any web task on an agent browser ("use your browser", "check the page", "log in and look"), after pick-browser.
---

# Drive an agent browser

> **CLOSE EVERY BROWSER YOU OPEN. The task is not finished while one is still open.**
> - Close it **as soon as you have what you needed from it**: before you reply, before you ask the user a question, and
>   before you switch to another browser (such as the user's own Chrome). Don't save it for the end of the task: a
>   multi-turn task may never reach "the end".
> - Then run `local-browsers.sh`. Done means it lists nothing of yours and nothing with `"mcp": null`.
> - The only exception is a page the user has to act on (a sign-in, a final check). Keep that one tab, say it is open,
>   and close it once they are done.

`$PLUGIN` below is this plugin's root: two directories above this skill's base directory. Every script prints JSON.

## Before you start (local browsers)

- **Reuse, don't multiply.** `mcp__<server>__browser_tabs` `{"action":"list"}` first. If a tab is open, work in it
  (or add one tab). Don't open a new isolated context or a second browser for a new task.
- `$PLUGIN/scripts/local-browsers.sh` lists every Playwright-managed browser on this machine with its age and
  owning MCP. Note the PIDs that exist before you start, so you know at the end which ones are yours.
  Kill any with `"mcp": null` straight away: they are leftovers from an earlier session.
- **Load this skill before the first browser call**, not after the desktop is cluttered.
- **Never call `browser.newContext()`, `launch()` or `context.newPage()` in `browser_run_code_unsafe` on a local
  (headed) browser.** In Firefox each new context is a separate window on the user's desktop, `browser_tabs` does not
  list it, and `browser_close` does not close it. Use the `page` you are given.

## Testing a page (phone size, taps, several cases): headless, no windows

Checking how your own site behaves needs no login and nothing on screen. Use a headless browser, such as the gateway's
`playwright` server (`toolbox__call_tool playwright__browser_run_code_unsafe`; it reaches tailnet addresses). There a new
context is invisible, and it is the only way to get touch emulation (`isMobile`, `hasTouch`). Run one context at a time and
close it in `finally`, because a failed tap or a timeout skips any close at the end of the script:

```js
async (page) => {
  const ctx = await page.context().browser().newContext({ viewport: { width: 393, height: 830 }, isMobile: true, hasTouch: true });
  try {
    const p = await ctx.newPage();
    p.setDefaultTimeout(5000); // well under the tool's own timeout
    // goto, tap, evaluate
  } finally { await ctx.close(); }
}
```

If only the width matters, `browser_resize` on the existing tab is enough.

## Driving

**Shared profiles** (lan/vps browsers the user also watches): check `browser_tabs` first and open a new tab rather
than navigating one they have open. Never log out or clear site data: those sessions are theirs.

1. `browser_navigate` → `browser_snapshot` → act by `ref` (`browser_click`, `browser_type`, `browser_fill_form`). Re-snapshot after anything that changes the page.
2. Prefer the snapshot to screenshots. Take a screenshot only when the user wants to see something, or when layout matters.
3. A local browser stays on the agent's desktop and never takes focus. **Don't switch the user's view yourself.** When
   there's something worth seeing, ask; on a yes, follow `show-me`.
4. **Through a gateway** (`mcp_route: "gateway"` in the registry, tools called via the gateway's toolbox): element
   `ref`s and modal state (file choosers) usually don't survive between calls. Click by CSS selector (`browser_click`
   `{"target": "#id"}`), read with `browser_evaluate`, or do a multi-step action in one `browser_run_code_unsafe` call.
   Files to upload must exist on the browser's host, not this machine. See the entry's `ops_doc`.
5. Login wall: check the browser's `login_source` (`registry.py get <id>`). `chrome-cookies`: the user signs in in
   their Chrome and the agent browser picks it up at its next launch. `manual-in-viewer`: give them the viewer URL and wait.

## When done (always, also on failure or a change of plan)

0. If any script made extra contexts, close them first (they are invisible to `browser_tabs`):
   `async (page) => { const own = page.context(); for (const c of own.browser().contexts()) if (c !== own) await c.close(); }`
1. Close every tab you opened: `browser_tabs` `close`, then `browser_close` on the last one. With Playwright
   MCP 0.0.85, closing the last tab ends the browser process (confirmed 2026-11-15).
2. Local: `local-browsers.sh` again. Any browser that wasn't there at the start and is still running is a
   leftover: close it through its MCP, or `local-browsers.sh kill <pid>` if its MCP is gone. **`"mcp": null` means no
   agent is driving it: kill it even if it predates your task.** Leave alone only older browsers that still have an `mcp`.
   KDE session restore reopens agent browsers left running at logout as blank "Nightly" windows with `--sm-client-id`
   and no MCP, one window per leftover, at every login (seen 2026-12-31: three windows, one PID).
3. If you switched the user's view (`show-me`), offer to switch back.
4. Exception: the user asked to keep it open. Then say it's still open.
5. A call the user interrupts, or that times out, still leaves its windows open. Run steps 0-2 straight after it.

Added 2027-01-01: an agent did a lookup in the agent browser, moved on to the user's Chrome and replied several times
with the first window still open, next to a leftover from session restore. It had not loaded this skill, and the close
step only said "when done". Hence the rule at the top.

Added 2026-12-28, after an agent opened a new Firefox window per test case and a timeout left them on the user's desktop.
