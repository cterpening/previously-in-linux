# Previously in Linux: Ubuntu fixes an rsync regression

December 16, 2026 · 1:06 · AI-generated narration

## Transcript

### 0:00 · Headlines

Previously in Linux. If a backup job started behaving differently after the last rsync update, Ubuntu has a follow-up to check. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:15 · What changed

On December sixteenth, Ubuntu issued a follow-up for an rsync regression on Ubuntu twenty-two oh four and twenty-four oh four. The notice lists the affected releases and the updated package versions. This is a package update for those Ubuntu releases. It is separate from the kernel updates that Ubuntu published for older releases under Ubuntu Pro.

### 0:39 · What to check

Which machines actually run your transfers? Check the source and destination, then compare their installed packages with the notice. Apply the update through your normal package process. Run one representative copy with the flags and permissions your backup job actually uses, then try restoring a test file. A completed transfer is useful, but the restore tells you whether the copy can do its job when you need it.

## Sources

- [Ubuntu: rsync regression update](https://ubuntu.com/security/notices/USN-9222-2)
