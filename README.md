# HarmonyOS Command Line Tools mirror

Mirror of `commandline-tools-linux-x64-26.0.0.461.zip` for CI use.
The zip exceeds the 2 GiB release-asset limit, so it is split into parts.

Reassemble:

```bash
cat clt.zip.part00 clt.zip.part01 > commandline-tools-linux-x64-26.0.0.461.zip
sha256sum -c <<< "b046da0a1a06fe13b3d82d198738abc54788d79c6c9d07c36617ec7fc31a3b3b  commandline-tools-linux-x64-26.0.0.461.zip"
```
