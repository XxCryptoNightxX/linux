# Linux 5.2.0-rc4 reference snapshot

This personal fork is a historical reference and learning copy, not a current kernel release or a statement of supported production use.

The reviewed base is `01ccc3ad44130458769646204449e2e4124f15da`. Its root Makefile declares `VERSION = 5`, `PATCHLEVEL = 2`, `SUBLEVEL = 0`, and `EXTRAVERSION = -rc4`. Those source fields establish the snapshot label; no kernel build, boot, runtime, driver or security evaluation was performed.

Keep new experiments on a separate topic branch tied to a deliberately selected upstream tag or commit. Record that base and the purpose of each patch. Consult the existing `Documentation/process/submitting-patches.rst` before planning an upstream contribution; this note does not submit one.

Windows note: this historical tree contains paths named `aux.c`/`aux.h`, which ordinary Windows Git checkouts may reject. This documentation change was prepared from Git tree objects without checking out those paths. It does not bypass path protections, change global Git configuration or imply that Windows can build this kernel tree.
