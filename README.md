# 48423

helm-values: a replacement update that also pins a digest crashes in
`doAutoReplace` when the image's `repository` and `tag` are separate keys.

## Current behavior

`values.yaml` has the image name and tag in separate keys:

```yaml
nginx:
  image:
    repository: docker.io/nginxinc/nginx-unprivileged
    tag: 1.31.7-alpine
```

`renovate.json` pins Docker digests (`pinDigests: true`) and renames
`docker.io/nginxinc/nginx-unprivileged` to `docker.io/nginx/nginx-unprivileged`
with `replacementNameTemplate`.

The replacement update gets a `newDigest`, but the current value has no
digest. Renovate can't create the replacement branch. The debug log shows:

```
DEBUG: depName not found in string to replace
DEBUG: Found depName at index …
DEBUG: doAutoReplace error
  TypeError: Cannot read properties of undefined (reading 'length')
    at matchAt (lib/util/string.ts:11:49)
    at doAutoReplace (lib/workers/repository/update/branch/auto-replace.ts:445:11)
WARN: Error updating branch: update failure
```

Without the `pinDigests` rule, the same replacement works: the branch changes
only the `repository:` line. With the name and tag on one line (for example
a Dockerfile `FROM docker.io/nginxinc/nginx-unprivileged:1.31.7-alpine`), the
replacement works with `pinDigests` too.

Seen on Renovate 44.263.6 (self-hosted CLI).

## Expected behavior

The replacement branch is created, changing `repository:` to
`docker.io/nginx/nginx-unprivileged` and `tag:` to
`1.31.7-alpine@sha256:…`. At minimum, Renovate does the rename without
crashing.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/48423
