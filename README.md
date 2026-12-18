# scoop-drishti

A Scoop bucket for [Drishti](https://samrudh2006.github.io/drishti/), a voice and screen agent for Windows.

```powershell
scoop bucket add drishti https://github.com/Samrudh2006/scoop-drishti
scoop install drishti
```

That is the whole install. `scoop uninstall drishti` removes it again.

## What it installs

Drishti 0.1.4, from `Drishti-0.1.4-setup.exe` on the [GitHub release](https://github.com/Samrudh2006/drishti/releases/tag/v0.1.4). Scoop downloads it, checks its SHA256, and **unpacks** the installer into `%USERPROFILE%\scoop\apps\drishti\current` instead of running it.

That is Scoop's own idiom for an Inno Setup installer. The manifest says `"innosetup": true`, so Scoop pulls in `innounp` (Inno Setup Unpacker) as a dependency and uses it to take the files out of the setup executable. Nothing is installed the way the setup program would install it:

- nothing is written to `%LOCALAPPDATA%\Programs`, to Apps and Features, or to the registry
- no uninstaller of the setup's own is registered
- `drishti` on your PATH and a "Drishti" entry in the Start menu are the shims Scoop makes
- uninstalling is `scoop uninstall drishti`, which deletes the folder

Inside the app folder, `drishti-client.exe` is the window and floating icon, and `drishti\drishti.exe` is the brain it starts by itself.

## What it does not do

- It does not give Drishti a model. Set `OPENROUTER_API_KEY` before starting it, or point it at a local model. Without one it plans and does not act, and it says so on every start.
- It does not bundle the speech weights. The weights for a language (186 MB) download once, hash-checked, the first time you use that language.
- It does not sign anything. Drishti is not code-signed, so the first start shows the SmartScreen prompt: More info, then Run anyway.
- It does not add a service, a startup entry, or anything that runs without you.
- It is not one of the buckets in `scoop bucket known`. You add it by URL, as above.
- It does not update the app from inside the app. `scoop update drishti` moves you to the newest version this bucket knows about.

## Versions

| Version | Asset | Size | SHA256 |
| --- | --- | --- | --- |
| 0.1.4 | `Drishti-0.1.4-setup.exe` | 86,199,224 bytes | `0f537861e77f7d3d8b4d54509ea8dc9d4463758869de226d641fbfe7e8a7b514` |

The manifest is updated by hand when Drishti publishes a release. `checkver` and `autoupdate` point at the release assets, so the bucket can be moved forward with the usual Scoop tooling.

## Validation

`.github/workflows/validate.yml` runs on a Windows runner on every push. It installs Scoop, adds this bucket by its public URL, runs `scoop install drishti`, and then checks that the client and the brain are where the manifest says, that the `drishti` shim is on PATH, and that the Start menu entry exists. That run is the evidence that the manifest works for someone who is not its author.

The hash check is Scoop's own: if the SHA256 in the manifest did not match the published asset, the install would stop before extracting anything.
