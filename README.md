# beszel-deb

Debian packaging for the [beszel](https://github.com/henrygd/beszel) agent,
built on OBS (`home:polter:devass/beszel-agent`) straight from this repo via
scm-sync. The upstream source is the `beszel/` git submodule; OBS fetches the
Go modules and the Go toolchain from the top-level `go.sum`.

Clone with `git clone --recurse-submodules`.

## Bumping to a new upstream release

```sh
git switch -c bump-0.22.0
debian/bump.sh 0.22.0
# review the diff, add notable changes to debian/changelog
git add -A && git commit -m "Bump upstream to v0.22.0"
git push -u origin HEAD && gh pr create --fill
```

OBS test-builds the pull request. Merging it to `main` rebuilds and publishes
the package.

## Local build

The build needs `build-gomodcache/`, which OBS fetches from `go.sum`. `osc`
downloads the same assets, so build locally through it:

```sh
osc co home:polter:devass beszel-agent && cd home:polter:devass/beszel-agent
osc build Debian_13 x86_64
```
