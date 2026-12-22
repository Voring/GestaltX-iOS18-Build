# GestaltX iOS 18 build

Builds an iOS 18.0 – 27.4 Beta compatible GestaltX IPA from
[huami1314/GestaltX](https://github.com/huami1314/GestaltX) plus `ios18.patch`,
on a GitHub-hosted macOS runner.

- `ios18.patch` — the whole compatibility change (deployment target 18.0, version
  gates, iOS 18 – 25 MobileGestalt access chain, descriptor auto-detection, docs).
- `.github/workflows/build.yml` — clones upstream, applies the patch, builds the
  native device console and the app, signs ad-hoc, publishes the IPA to a Release.

Apply the patch to your own checkout with:

```sh
cd GestaltX
git apply /path/to/ios18.patch
```
