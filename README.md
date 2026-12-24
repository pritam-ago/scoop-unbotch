# scoop-unbotch

A [Scoop](https://scoop.sh) bucket for [unbotch](https://github.com/pritam-ago/unbotch), on Windows.

```powershell
scoop bucket add unbotch https://github.com/pritam-ago/scoop-unbotch
scoop install unbotch/unbotch
unbotch -v
```

- `unbotch`: the latest release.
- `unbotch-beta`: the current test version. Install one or the other, not both:
  `scoop uninstall unbotch` first, then `scoop install unbotch/unbotch-beta`.

Each manifest downloads the release's Windows zip (Intel/AMD or ARM) and checks it against the
release's SHA256 checksum. CI checks every manifest against Scoop's schema and installs it with
Scoop on Windows.
