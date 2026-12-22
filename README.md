# talos-installer

Talos installers for hosts whose hardware the
[slipmesh/talos-installer](https://github.com/slipmesh/talos-installer) installer does not drive.
Each profile is that release's installer with more of the release's extensions, baked by its
`make release-installer`: the same kernel, initramfs and extensions, nothing rebuilt here.

| profile | adds | arch | image |
| --- | --- | --- | --- |
| `amdgpu` | `amdgpu` | amd64 | `ghcr.io/svaroglab/talos-installer/amdgpu:<release tag, + as ->` |

The release is `SLIPMESH_RELEASE` in `versions.env`; the image's tag is that release's, so a node
on a profile runs the same Talos as one on the release's own installer.

```sh
talosctl -n <node> upgrade --image ghcr.io/svaroglab/talos-installer/amdgpu:v1.15.0-rc.0-sm.7
```

## Builds

A pull request bakes every profile without publishing it. A push to `main` publishes every profile
whose image for `SLIPMESH_RELEASE` does not exist yet, and leaves an existing one as it is.

To move to a new release, set `SLIPMESH_RELEASE` to it through a pull request. Every extension a
profile takes has to be public in the release's packages,
`ghcr.io/slipmesh/talos-installer/extensions/<name>`: the imager pulls them without credentials.
A new profile is a row of the `installer` job's matrix in `.github/workflows/ci.yml`: its name, its
arch and runner, and `extra`, the extensions it adds.

The first push of a profile creates its ghcr package private: set it public in the package's
settings before a node pulls it.

## Local build

Needs Docker with `docker buildx`, `make`, `git` and `jq`:

```sh
. ./versions.env
git clone --depth 1 --branch "$SLIPMESH_RELEASE" https://github.com/slipmesh/talos-installer slipmesh
make -C slipmesh release-installer TARGET_ARCH=amd64 VERSION="$SLIPMESH_RELEASE" EXTRA=amdgpu \
  INSTALLER_IMAGE=registry.example/talos-installer/amdgpu:"${SLIPMESH_RELEASE//+/-}"
```

## License

Apache-2.0, see [LICENSE](LICENSE).
