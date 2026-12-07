# The `gx` branch

sokol_gp as the GX language bundles it (`modules/sokol/c` in the GX repo): upstream
[edubart/sokol_gp](https://github.com/edubart/sokol_gp) at a fixed revision, and GX's
changes on top, one commit each (the port of 2026-03 is not marked line by line;
its commit is the record; later changes are marked `// GX:`).

- Upstream: `d2af9f4ef58850b6599a9aea6edaa7bd79ce67b4` (2025-01-09)
- Runs on: [devdad/sokol](https://github.com/devdad/sokol), branch `gx` (the sokol_gfx it is ported to)
- Tags: `gx-<upstream short sha>-<n>`, the one GX bundles is named in its `modules/sokol/UPSTREAM.md`

Moving to a newer upstream:

```
git fetch upstream
git rebase --onto <new upstream sha> <old upstream sha> gx
git push --force-with-lease origin gx
git tag gx-<new short sha>-1 && git push origin --tags
```

Only GX's own commits can conflict. Drop one when upstream has the same fix.
Update this file's upstream line in the same rebase.
