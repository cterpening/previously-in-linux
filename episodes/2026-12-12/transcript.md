# Previously in Linux: NixOS upgrade watch and Ubuntu’s kernel update

December 1–12, 2026 · 1:43 · AI-generated narration

## Transcript

### 0:00 · Opening

A new kernel is not always a reason to upgrade. A distro that stops getting security updates is. This is Previously in Linux, covering December first through the twelfth. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:18 · NixOS: plan the upgrade

NixOS twenty-six point eleven came out on December third. The release that matters most this month might be the one you already have. NixOS twenty-six point oh five stops receiving security updates after December thirty-first. If you’re still on that version, read the breaking changes for the packages and services you run. Test the upgrade on a nonproduction machine before moving anything you depend on.

### 0:45 · Ubuntu: a reboot and a module check

Canonical published Ubuntu kernel security updates on December tenth. The advisory calls for a reboot after a standard update. It also flags a change to the kernel interface that can require rebuilding third-party modules. Standard package upgrades normally take care of that rebuild. If you maintain your own kernel modules, check those before the reboot, then confirm you’re running the updated kernel afterward. Match the advisory to your Ubuntu release and kernel package.

### 1:18 · Kernel watch and One More Byte

Upstream Linux released seven point three point eight as a stable update on December sixth. Seven point four release candidate six was for testing, not the next stable release. Your distribution decides which kernel and fixes it ships, so start with its release notes. One More Byte: a release candidate is an invitation to test, not an invitation to cancel your weekend. Thanks for listening.

## Sources

- [NixOS 26.11 release notice](https://nixos.org/blog/announcements/2026/nixos-2611/)
- [Canonical: Ubuntu security notice USN-9765-1](https://ubuntu.com/security/notices/USN-9765-1)
- [The Linux Kernel Archives](https://www.kernel.org/)
- [Kernel.org: release categories](https://www.kernel.org/category/releases.html)
