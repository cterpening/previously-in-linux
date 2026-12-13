# Previously in Linux: OpenZFS 2.4.5 adds Linux 7.3 support

December 3, 2026 · 0:48 · AI-generated narration

## Transcript

### 0:00 · Opening

This is Previously in Linux for December 3. This independent briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:10 · OpenZFS 2.4.5 adds Linux 7.3 support

OpenZFS released version two point four point five. Its upstream notes now list compatibility with Linux kernels through seven point three. That is not a promise for seven point four, and it doesn’t mean your distribution’s packages have arrived. If ZFS holds your root filesystem or important data, treat the new kernel and storage module as a pair. Check that your distribution supplies a matching build, test a reboot with a nonproduction machine, and make sure the pool imports cleanly. Keep a known-good kernel available until that check passes.

## Sources

- [OpenZFS 2.4.5 upstream release](https://github.com/openzfs/zfs/releases/tag/zfs-2.4.5)
