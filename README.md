# Wobbly-CWAN/.github

Org-wide files for [Wobbly-CWAN](https://github.com/Wobbly-CWAN):

- `profile/README.md`: the org's public profile page.
- `.github/workflows/mod-build.yml`: reusable build workflow for mods.

## `mod-build.yml`

Builds a BepInEx mod, packages it as a CWAN-ready zip, and on `v*` tags creates the GitHub release.

```yaml
jobs:
  build:
    uses: Wobbly-CWAN/.github/.github/workflows/mod-build.yml@main
    permissions:
      contents: write
    with:
      project: src/MyMod/MyMod.csproj
      mod-id: MyMod        # catalog identifier, also the folder inside the zip
      # assembly-name: X   # only if the DLL name differs from mod-id
      # pack: true         # also produce a nupkg artifact
```

What it produces:

- Artifact `mod-zip`: `<mod-id>-<version>.zip` containing `<mod-id>/<assembly>.dll`, plus `.pdb`/`.xml` and the repo's license files if present. A CWAN install stanza of `find: <mod-id>` with `install_to: BepInEx/plugins` installs it.
- Artifact `nupkg` (when `pack: true`).
- On a `v1.2.3` tag, the version is `1.2.3` (passed as `-p:Version`), and a GitHub release named after the tag gets the zip. Otherwise the version comes from the project's `<Version>`.

NuGet publishing has to happen in the mod's own workflow file, because nuget.org trusted publishing checks which workflow file requested the token. Download the `nupkg` artifact in a job of your own and push it from there.

## License

LGPL-3.0 (see `LICENSE`, which supplements the GPL-3.0 in `COPYING`).
