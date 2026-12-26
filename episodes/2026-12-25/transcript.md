# Ubuntu 26.10: Check your Anacron package

Coverage: December 25, 2026. AI-generated narration.

## 0:00 · Intro

Previously in Linux. If you run Ubuntu 26.10, check whether Anacron is installed. Canonical issued a security fix for the job scheduler on December 25. This briefing uses AI-generated narration.

## 0:17 · From our network

For updates on Terraform, OpenTofu, and Kubernetes, try our sister show, Previously in Infrastructure as Code. The link is in the notes.

## 0:26 · Anacron security update

Anacron runs scheduled jobs that may have been missed while a machine was off. Canonical says the affected package contained a backdoor that could let a local attacker run programs with administrator privileges. The notice lists Ubuntu 26.10. It does not list the long-term support releases. That is the scope of this notice, not a claim about every distribution or package source.

## 0:51 · What to check

On Ubuntu 26.10, check whether you have the Anacron package and which version is installed. If it is installed, apply the standard security update from Ubuntu. The fixed package is version 2.3-50ubuntu1.1, listed in the show notes. After updating, verify that the installed version matches the fix or that your system has a later supported package. If you manage several machines, check the installed package across the fleet rather than assuming every Ubuntu host is on the same release. The advisory and the exact version are linked in the notes.

## Sources
- [Canonical security notice USN-9926-1: affected release and fixed package](https://ubuntu.com/security/notices/USN-9926-1)
- [Sister show: Previously in IaC](https://iac.previouslyinpodcasts.com/)
