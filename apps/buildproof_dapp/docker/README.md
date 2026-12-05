# Docker image (bun)

`../Dockerfile` installs and builds the dapp with bun, using this folder as a
small bun workspace instead of the pnpm monorepo:

- `package.json`: the workspace root used inside the image. It lists only the
  dapp and the workspace packages it imports (`1ui`, `api`, `buildproof_ui`,
  `graphql`).
- `bun.lock`: pins every version. The image installs with `--frozen-lockfile`,
  so the build fails if the lockfile is out of date.

## After changing a dependency

Any change to the dependencies of the dapp or of those four packages needs a
fresh `bun.lock`. From the repository root:

```sh
tmp=$(mktemp -d)
mkdir -p "$tmp/apps/buildproof_dapp"
cp apps/buildproof_dapp/docker/package.json "$tmp/"
cp apps/buildproof_dapp/docker/bun.lock "$tmp/" 2>/dev/null || true
cp apps/buildproof_dapp/package.json "$tmp/apps/buildproof_dapp/"
for p in 1ui api buildproof_ui graphql; do
  mkdir -p "$tmp/packages/$p" && cp "packages/$p/package.json" "$tmp/packages/$p/"
done
(cd "$tmp" && bun install --lockfile-only)
cp "$tmp/bun.lock" apps/buildproof_dapp/docker/bun.lock
```

## Coolify

- Build pack: Dockerfile. Base directory `/`, Dockerfile location
  `/apps/buildproof_dapp/Dockerfile`. Port `8080`.
- `VITE_*` variables are read at build time: mark them as Build Variables.
  They end up in the browser bundle, so they must not hold secrets.
- `INTUITION_PIN_API_KEY` is a runtime variable (not a build variable). The
  server uses it to pin hackathon atoms to IPFS; without it, submitting a
  hackathon fails with "IPFS pinning is not configured on this server".
  No Pinata key is needed.
