# Previously in Linux: Debian 13: patch the kernel, then verify it is running

December 7, 2026 · 0:48 · AI-generated narration

## Transcript

### 0:00 · Opening

This is Previously in Linux for December 7. This independent briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:10 · Debian 13: patch the kernel, then verify it is running

Debian published kernel security updates for Debian thirteen, Trixie. The advisory names six point twelve point one twenty-one dash one as the fixed Debian source package version. This is a Debian package update, not a reason to install an upstream kernel. If you run Trixie, check the advisory against the package installed on your hosts. Roll the update through your usual maintenance process, reboot in a planned window, and confirm the updated kernel actually booted. If you use multiple kernel tracks or custom images, check each against its own advisory.

## Sources

- [Debian security advisory for the Linux kernel](https://lists.debian.org/debian-security-announce/2026/msg00610.html)
