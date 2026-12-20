# Packaging

How toppingctl reaches package managers (#22). Every Linux package installs the binary,
the udev rule at `/usr/lib/udev/rules.d/70-toppingctl.rules` (from
[`linux/`](linux/README.md)) and both licences.

| Directory | What | Published to |
|---|---|---|
| [`aur/toppingctl-bin/`](aur/toppingctl-bin/PKGBUILD) | PKGBUILD + .SRCINFO from the release archives (x86_64, aarch64) | AUR `toppingctl-bin` |
| [`aur/toppingctl/`](aur/toppingctl/PKGBUILD) | PKGBUILD + .SRCINFO built from source with cargo | AUR `toppingctl` |
| [`brew/toppingctl.rb.in`](brew/toppingctl.rb.in) | Formula template, prebuilt archives for macOS and Linux | `asd-303/homebrew-tap` |
| `[package.metadata.deb]` in [`Cargo.toml`](../Cargo.toml) | cargo-deb metadata (amd64, arm64) | release assets + `asd-303/apt` |

## The release flow

1. A `v*` tag runs [`release.yml`](../.github/workflows/release.yml): it builds the four
   archives and the two `.deb`s, and drafts a release with them and `SHA256SUMS`.
2. Kyriakos reviews the draft and publishes it.
3. Publishing runs [`packages.yml`](../.github/workflows/packages.yml):
   - `render` (no secrets) downloads `SHA256SUMS` and the debs, hashes GitHub's tag
     archive for the source package, and renders the AUR files and the formula with
     `scripts/package.sh render`;
   - `aur` pushes both PKGBUILDs to AUR (skipped, with a notice, when `AUR_SSH_KEY` is
     empty);
   - `brew` commits `Formula/toppingctl.rb` to the tap;
   - `apt` adds the debs to the apt repo, regenerates its indexes and signs them;
   - `check-aur`, `check-apt`, `check-brew` install from each the way a user would and
     check `toppingctl --version` (and, on Linux, the udev rule).

   Nothing is committed or pushed unless a file changed, so re-running the workflow
   ("Re-run jobs") for the same version is a no-op. Pre-releases are not published.
   AUR and the tap never go backwards: re-running an older release's run (or publishing
   a patch for an older line) leaves a newer published version in place, with a notice,
   and the install checks then report that newer version as a mismatch.

Rendering by hand:

```sh
scripts/package.sh render aur  v0.2.0 SHA256SUMS out/aur    # out/aur/<pkg>/{PKGBUILD,.SRCINFO}
scripts/package.sh render brew v0.2.0 SHA256SUMS out/brew   # out/brew/toppingctl.rb
```

`render aur` needs `toppingctl-<tag>-source.tar.gz` in `SHA256SUMS`: the sha256 of
`https://github.com/asd-303/toppingctl/archive/refs/tags/<tag>.tar.gz`. It always
sets `pkgrel=1`; bump `pkgrel` by hand for a packaging-only fix. Passing `packaging/aur`
as the output directory bumps the in-repo files.

## Installing from the in-repo PKGBUILD

The files in `packaging/aur/` are ready to build as they are, for the version they name
(bump them with `render aur` after a release). Until the AUR packages exist, or to
build without an AUR helper:

```sh
git clone git@github.com:asd-303/toppingctl.git
cd toppingctl/packaging/aur/toppingctl-bin   # or packaging/aur/toppingctl, from source
makepkg -si
```

## One-time setup (Kyriakos)

Agents don't do these: they need accounts, keys and repo admin.

### 1. AUR

1. Log in to <https://aur.archlinux.org> and generate a key used only for CI:
   `ssh-keygen -t ed25519 -N '' -C 'toppingctl CI' -f aur-ci`.
2. Add `aur-ci.pub` under *My Account → SSH Public Key*.
3. Store the private key: `gh secret set AUR_SSH_KEY --env release -R asd-303/toppingctl < aur-ci`,
   then delete `aur-ci` locally.

`toppingctl` and `toppingctl-bin` don't exist on AUR yet: the first push creates both
package bases.

**Turning the AUR push on later.** With `AUR_SSH_KEY` empty or unset, the `aur` job
skips the push with a notice and `check-aur` installs from the rendered PKGBUILDs
instead. Set the secret (step 3) and re-run the workflow for the latest release; from
then on `check-aur` installs from AUR.

### 2. The two repos (done)

`asd-303/homebrew-tap` and `asd-303/apt` exist (public, `main`, README only);
`apt` has GitHub Pages serving `main` at `/`, so <https://asd-303.github.io/apt/>. The
equivalent commands, for the record:

```sh
gh repo create asd-303/homebrew-tap --public --add-readme
gh repo create asd-303/apt --public --add-readme
# then apt: Settings -> Pages -> Deploy from a branch -> main, / (root)
```

Leave `main` unprotected on both repos (or let the token push), since the workflow pushes
to it.

### 3. The apt signing key (done)

A dedicated ed25519 key that signs only the apt repo: uid `toppingctl apt repository`,
fingerprint `91A86B2085944347FA9C7F92F29E31E08B5B2DCE`, no passphrase (it lives only in
the `release` environment as `APT_GPG_PRIVATE_KEY`, an armored export). Its public key
is committed to the apt repo as `toppingctl.asc`; `scripts/package.sh apt-repo` exports
it only if that file is missing. Users dearmor it into `/etc/apt/keyrings/toppingctl.gpg`
and point `signed-by=` at it (see the README).

Generating a replacement the same way:

```sh
export GNUPGHOME="$(mktemp -d)"
gpg --batch --passphrase '' --quick-gen-key 'toppingctl apt repository' ed25519 sign 3y
fpr="$(gpg --with-colons --list-secret-keys | awk -F: '$1 == "fpr" { print $10; exit }')"
gpg --armor --export-secret-keys "$fpr" |
  gh secret set APT_GPG_PRIVATE_KEY --env release -R asd-303/toppingctl
gpg --armor --export "$fpr" > toppingctl.asc        # commit to asd-303/apt
gpg --armor --gen-revoke "$fpr" > toppingctl.revoke.asc   # keep offline
rm -rf "$GNUPGHOME"
```

A new key also means updating the fingerprint in the README and in `check-apt`
(`packages.yml`), and users re-fetching `toppingctl.asc`.

### 4. Deploy keys and the `release` environment

The tap and the apt repo are pushed over SSH with one write **deploy key** each, so a
leaked key can only touch that one repo, and nothing expires.

```sh
for r in homebrew-tap apt; do
  ssh-keygen -q -t ed25519 -N "" -C "toppingctl-release->$r" -f "$r-ci"
  gh api "repos/asd-303/$r/keys" -f title="toppingctl release (write)" \
    -f key="$(cat "$r-ci.pub")" -F read_only=false >/dev/null
done
gh secret set TAP_DEPLOY_KEY --env release -R asd-303/toppingctl < homebrew-tap-ci
gh secret set APT_DEPLOY_KEY --env release -R asd-303/toppingctl < apt-ci
shred -u homebrew-tap-ci apt-ci
```

The `release` environment (*Settings → Environments*) allows deployments from `v*` tags
only, so nothing but a release run can read its four secrets: `AUR_SSH_KEY`,
`TAP_DEPLOY_KEY`, `APT_DEPLOY_KEY`, `APT_GPG_PRIVATE_KEY`.

### 5. First run

Publish the next release (v0.1.0 predates `packages.yml` and its debs, so it isn't
published to package managers). Watch the `Packages` run: the three publish jobs, then
the three install checks.

## Rollback

- AUR: push a PKGBUILD for the previous version with a higher `pkgrel` (AUR has no
  delete for a single version).
- Homebrew: revert the commit in `asd-303/homebrew-tap`.
- apt: remove the deb from `pool/` in `asd-303/apt`, then regenerate and re-sign
  the indexes (re-run `scripts/package.sh apt-repo` with a deb, or by hand), and push.
