---
name: show-the-fix
description: Record and verify a UI bug fix in a browser or mobile simulator. Use when asked to demonstrate a regression, provide before-and-after video evidence or show that a fix survives a refresh.
---

# Show the fix

Keep recording through the first action that could prove you wrong.

1. Define the failing user action, expected outcome, and one follow-up that could expose a false success. For persistence, reload from the server. For a permissions change, reopen as the affected test role.
2. Use the project's existing test runner and authorized local or staging environment. Use a disposable account with representative, approved data. Keep private details, notifications and credentials out of the capture. Never write to production or perform a real purchase.
3. Capture the original bug before editing, using the project's browser recorder or simulator capture. Preserve existing work. If the fix already exists, use a separate clean baseline if available. Never stage a fake failure.
4. If asked to fix the bug, make the smallest appropriate change and add a regression test. Reset the test fixture and repeat the same steps at the same viewport with the same test account. Keep each take continuous through the follow-up. Wait for the actual response and show the settled result.
5. Check the recorded files play, inspect the critical frames, and compare the visible outcome to the expected state. If the bug persists, report it or iterate within scope. If recording, access or a baseline is unavailable, state exactly what is missing.
6. Return local paths to before and after clips, the decisive timestamp for each, the test result and any limits. Include a short PR-ready summary. Upload or attach only when authorized.

## Avatar example

Start with the blue test avatar. Upload the orange one and save. Wait for the save response. Reload, then reopen the profile from navigation. The old bug restores blue. A passing run still shows orange. Confirm the persisted profile points to the new asset if the test harness supports it. A success toast alone is insufficient.

## Search example

Click the filter once. Type the first half of a query, wait for the filtered results to settle, then send the remaining keystrokes to the active page. Do not target the search locator again. It could silently restore focus and hide the bug. Check focus, the complete query, and the matching cards. Verify that intentionally tabbing away does not pull focus back.

## Capture fallback

If video recording is unavailable, capture timestamped browser frames during the same uninterrupted run. Preserve their timing when encoding, identify this method in the handoff, and label any added keystroke overlays. If you only have isolated stills, report that limitation. Never represent reconstructed actions as observed video.
