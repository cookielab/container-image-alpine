# cookielab/alpine

This container image is base image for all alpine variants of cookielab images.

On top of original alpine image it contains user `container` with _uid_ `1987`.
And work dir is set to `/container` with is also home dir of `container` user.

## Release

Renovate opens a pull request when Alpine releases a new version
(`alpine_version` in `.github/workflows/container.yml`). After the merge,
make a release with the tag `<alpine_version>.<patch>`, for example `3.25.0`.
The build uses `alpine:<alpine_version>`, which always has the newest patch
release. Thus use the current Alpine patch number in the tag.
