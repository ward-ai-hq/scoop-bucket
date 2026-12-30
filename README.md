# Scoop bucket for Ward

[Ward](https://github.com/RicardoRB/ward-ai) runs quality gates for code written by coding agents.
The manifest installs the released binary, for Windows on x86_64 and ARM64.

```powershell
scoop bucket add ward https://github.com/ward-ai-hq/scoop-bucket
scoop install ward
```

Update with `scoop update ward`.

> **Ward 0.14.0:** its update notice recommends `install.ps1`, which would install a second copy.
> Use the command above instead. From 0.14.1, the notice names the right command.

Each Ward release writes `bucket/ward.json`; do not edit it by hand. Report problems in the
[Ward repository](https://github.com/RicardoRB/ward-ai/issues).
