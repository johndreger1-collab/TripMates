# Prompts for Claude Code

Copy and paste these. Keep them short: the detail lives in CLAUDE.md and documentation/.

## Each phase

> Do Phase B<n>. Follow CLAUDE.md: files and assumptions first, then build, then
> two-phone test steps, then update documentation/STATUS.md and open a PR.

## When a phone test fails

> Phone test for B<n> failed. Phone: <iPhone Safari / Android Chrome / installed app>.
> Step: <step>. Expected: <x>. Saw: <y>. Error text or screenshot: <…>.
> Find the cause before changing code, and tell me what you think it is.

## Pasting editor test results

> Here is the Execution log from `<suite>` in the Apps Script editor:
> <paste>. Interpret it, and fix anything that failed.

## The old app (fallback until B9)

> In the old app (legacy/apps-script): <problem or change>. Find the cause first;
> change only what is needed, and ask before clasp push.

## Before a trip

> We leave for <city> on <date>. Check documentation/STATUS.md and tell me what
> is not yet safe to rely on, what to test on both phones before we go, and what
> to re-verify in the Library for that city.
