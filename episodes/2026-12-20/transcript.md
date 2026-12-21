# Linux 7.4 is out upstream. Should you switch?

Linux 7.4 reached mainline on December 20, alongside Linux 6.18.70 on the longterm track. Here’s how to choose what to test without stepping outside your distribution’s support path.

## 0:00 · Intro

Previously in Linux. A new mainline kernel is out. But if you run a production system, the biggest version number isn’t necessarily the one you want. Here’s the distinction for December 20. This briefing uses synthetic narration.

[Short original 8-bit cue]

## 0:18 · From Previously In

If you work on clusters as well as hosts, try Previously in Infrastructure as Code. It covers Terraform, Kubernetes, and the changes that matter when you roll them out. The link is in the notes.

## 0:31 · What changed

Kernel.org lists Linux 7.4 as a mainline release on December 20. That’s the final 7.4 release, not another release candidate. On the same day, Linux 6.18.70 appeared on the longterm track. These are two different paths. The first gives testers a new mainline baseline. The second is another maintenance release in an existing branch. Neither listing tells you what your distribution has shipped.

## 0:59 · What to check

If you’re testing a driver or hardware change that needs 7.4, start with one representative machine. Check that it boots, that storage and networking come back, and that the workload you care about still runs. Keep the previous kernel available so you can roll back. If you’re maintaining a supported production host, start with your distribution’s package and advisory. Vendors can backport fixes, so the upstream version number alone doesn’t tell you which fixes are installed. After a planned reboot, check the running kernel, not just the package you installed.

## 1:35 · One More Byte

One more byte. On a machine with multiple kernels installed, the one on disk and the one running can be different. The reboot is the part that introduces them. Thanks for listening to Previously in Linux.

## Sources

- [Kernel.org: Linux 7.4 and Linux 6.18.70 release listings](https://www.kernel.org/)
- [Kernel.org: release tracks and distribution kernels](https://www.kernel.org/releases.html)
- [Previously in IaC](https://iac.previouslyinpodcasts.com/)
