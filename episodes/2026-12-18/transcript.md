# Previously in Linux: Ubuntu’s LXD security update reaches the candidate channel

December 18, 2026. AI-generated narration.

## Intro

Previously in Linux. Ubuntu has a security update for LXD, but the release channel matters. Here is what was available on December eighteenth. This briefing uses AI narration.

## What changed

Ubuntu says the LXD six point ten point four release includes fixes for all the critical and high severity issues in its latest advisory, along with some moderate issues. The patched snap is in the six candidate channel. Ubuntu had not announced it in six stable in that advisory. Fixes for the older four point oh, five point oh, and five point twenty-one long-term support branches were planned, not yet listed as available. Micro Cloud users should check the version of LXD that their deployment uses, too.

## What to check

First, find which hosts run LXD, and record their installed snap revision and tracking channel. Compare both with the table in Ubuntu's advisory. For example, if you run six stable in production, the presence of a candidate release does not mean your hosts have already received it. If your team's change policy permits candidate builds, test it on a representative host and confirm your workloads, networking, and backups still work before a wider rollout. If you have to stay on stable, use the advisory to track the stable release for your branch instead of assuming the fix arrived. The advisory and release notes are linked in the show notes. Thanks for listening to Previously in Linux.

## Sources

- [Ubuntu: LXD security update and channel status](https://discourse.ubuntu.com/t/security-advisory-fixes-available-for-multiple-vulnerabilities-affecting-lxd/93377)
- [Ubuntu: LXD 6.10.4 LTS release notes](https://discourse.ubuntu.com/t/lxd-6-10-4-lts-has-been-released/93344)
