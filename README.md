# codex-in-minds

Patches to the [codex](https://github.com/openai/codex) CLI for running it inside
[Minds](https://imbue.com), plus a one-command script that builds the patched
binaries on throwaway EC2 boxes.

Two goals, and everything here serves one or the other:

1. **Give the harness commands it can drive.** Settings changes should be one
   deterministic line, not a keyboard walk through an interactive picker.
2. **Stop the chat flow from being reshaped underneath the harness.** Minds
   watches a session's transcript; commands that silently start, switch, or
   destroy a thread make that view wrong.

## What the patch does

> ## **READ [`VERSION-AGNOSTIC-SEMANTIC-SPECIFICATIONS.md`](VERSION-AGNOSTIC-SEMANTIC-SPECIFICATIONS.md) BEFORE PATCHING A NEW VERSION.**
>
> That document is the contract — what the patched binary must *do*, for every
> codex version, with no source-level detail in it. Port it, don't port the
> diff.
>
> **If you are an agent: make sure the patches match their implementation
> description in the `patches/` folder.** Every patch has a sibling
> `patches/<version>-patch-details.md`; the patch and its description must
> agree. If they drift, one of them is wrong — fix it, don't paper over it.

In one paragraph: `/model <model> [effort]` and `/fast on|off` become real
inline commands instead of silent no-ops; session-reshaping commands
(`/new`, `/clear`, `/fork`, …) are withheld; queued input gets a lifecycle
ledger at `$CODEX_HOME/queued_input.jsonl` with an id that reaches the
transcript; and the effective model is mirrored to
`$CODEX_HOME/minds_model_state.json`.

Full semantics: **[VERSION-AGNOSTIC-SEMANTIC-SPECIFICATIONS.md](VERSION-AGNOSTIC-SEMANTIC-SPECIFICATIONS.md)**.
How 0.146.0 implements it, plus its test table: **[patches/0.146.0-patch-details.md](patches/0.146.0-patch-details.md)**.

---

## 1. Build the binaries

```sh
git clone https://github.com/minhtrinh-imbue/codex-in-minds
cd codex-in-minds
./build.sh --version 0.146.0
```

That is the whole thing. Roughly 15 minutes, a few dollars of EC2, and it
leaves three files in the directory you ran it from:

```
codex-linux-arm64
codex-linux-amd64
SHA256SUMS
```

What it does, in order: clones codex at tag `rust-v0.146.0`, applies
`patches/0.146.0.patch`, launches one EC2 builder per architecture, builds
**natively** on each (no cross-compilation, no qemu), runs the tests, smoke-runs
`codex --version` on the matching arch, pulls the binaries back, and terminates
everything.

**Prerequisites:** an authenticated `aws` cli, plus `ssh`/`scp`/`curl`. No local
Rust, no local Docker — that is the point. It runs fine from a Mac and does not
load your laptop.

| flag | |
|---|---|
| `--version X.Y.Z` | required; needs a matching `patches/X.Y.Z.patch` |
| `--arch arm64` or `--arch amd64` | build just one |
| `--keep` | leave the builders up to debug a failure |

**It will sit still near the end.** codex's release profile uses thin LTO across
~1000 crates, so the crate counter stops moving for several minutes during the
final link. That is not a hang.

**It always terminates.** Success, error, or Ctrl-C — the `trap` fires on every
path. `--keep` is the only way to leave instances running, and it prints the
terminate command when it does. Two `c7*.4xlarge` are about $1.30/hour.

---

## 2. Cut a release

```sh
gh release create v0.146.0 \
  codex-linux-arm64 codex-linux-amd64 SHA256SUMS \
  --title "codex 0.146.0 for Minds" \
  --notes "Patched codex 0.146.0: inline /model and /fast args, session-reshaping commands withheld."
```

> **This repo must stay public.** A workspace build `curl`s the release asset
> with no credentials, so flipping it private breaks image builds with a 404.

---

## 3. Install it into the workspace (dwt)

Two edits to `system/scripts/setup_system.sh`, against the `harnesses-dwt`
branch.

**Edit 1** — add a pin beside the others (the `CODEX_VERSION` line is ~line 39):

```sh
: "${CODEX_VERSION:=0.146.0}"
: "${CODEX_PATCH_RELEASE:=v0.146.0}"
```

**Edit 2** — paste this immediately after the existing codex install
(`npm install -g "@openai/codex@${CODEX_VERSION}"` / `command -v codex`,
~line 236):

```sh
# Replace the binary npm just vendored with a patched build that supports
# `/model <model> [effort]`; upstream makes that a silent no-op that looks like
# it worked (openai/codex#32212). npm still performs the install above -- we
# overwrite exactly one file inside it. The codex-code-mode-host binary beside
# it embeds V8 and is left alone, which is what keeps this patch cheap to carry.
codex_patch_arch="$(dpkg --print-architecture)"
case "${codex_patch_arch}" in
    arm64) codex_patch_sha256="25486fbc797e60d2ef9103a0c9d6ed7b22328f55ae371faecd62307c75e9d9e6" ;;
    amd64) codex_patch_sha256="17b34c09fe2937df29fe2b27d16bf1497fa74f2cb129e9db1ebaf05ee4afe227" ;;
    *) echo "Unsupported architecture for patched codex: ${codex_patch_arch}" >&2; exit 1 ;;
esac
# npm nests the platform subpackage, and the exact path differs between npm
# versions, so locate it rather than hardcoding it. Refuse ambiguity instead of
# picking one and patching the wrong install.
codex_vendored="$(find /usr/local/lib/node_modules/@openai -type f -path '*/vendor/*/bin/codex')"
if [ "$(printf '%s\n' "${codex_vendored}" | grep -c .)" != "1" ]; then
    echo "Expected exactly one vendored codex binary, found: ${codex_vendored:-none}" >&2
    exit 1
fi
# Same download-then-rename(2) dance as install_downloaded_binary (see its
# comment re: ETXTBSY on a live re-provision), with a checksum in the middle.
codex_patch_tmp="$(mktemp "${codex_vendored}.XXXXXX")"
curl -fsSL "https://github.com/minhtrinh-imbue/codex-in-minds/releases/download/${CODEX_PATCH_RELEASE}/codex-linux-${codex_patch_arch}" -o "${codex_patch_tmp}"
echo "${codex_patch_sha256}  ${codex_patch_tmp}" | sha256sum -c -
chmod 0755 "${codex_patch_tmp}"
mv -f "${codex_patch_tmp}" "${codex_vendored}"
codex --version
```

The two sums above are the ones in the `v0.146.0` release. If you cut a
new release, replace them with the values from that build's `SHA256SUMS` — the
binaries are not byte-reproducible across builds.

Three notes on why it is shaped this way:

- **It does not call `install_downloaded_binary`.** That helper fetches straight
  from a URL with no checksum, and every other download in this file is
  sha256-verified. The block above reproduces the helper's atomic
  download-to-temp-then-`mv` (which is what avoids `ETXTBSY` when re-provisioning
  a live workspace) and adds the verification step.
- **`dpkg --print-architecture` prints `arm64`/`amd64`**, which is exactly how the
  release assets are named. No translation table.
- **`codex --version` at the end** reports `0.146.0`, not `0.0.0`, because the
  build uses the release tag rather than main. So this doubles as a check that
  the right binary landed, and the pin stays consistent with
  `agent_types.codex.version` in `.mngr/settings.toml`.

---

## Verification

`build.sh` runs `cargo test -p codex-tui --lib minds_` on each builder and
refuses to produce a binary if it fails. The per-version test table, and the
measurement showing the patch adds no failures to upstream's suite, are in
**[patches/0.146.0-patch-details.md](patches/0.146.0-patch-details.md)**.

## Caveat

**Patches are per-version.** `patches/0.146.0.patch` is verified against that tag
and nothing else. A new codex release needs its own patch file — usually a
straight copy, since the touched code is stable, but it needs `git apply --check`
against the new tag rather than an assumption.

## Layout

```
build.sh                            the only script; --version is the only required flag
VERSION-AGNOSTIC-SEMANTIC-SPECIFICATIONS.md
                                    the contract every patch must satisfy, any version
patches/0.146.0.patch               code + tests, verified against tag rust-v0.146.0
patches/0.146.0-patch-details.md    how 0.146.0 satisfies the contract, and its tests
```

The binaries are glibc, built on `rust:1-trixie`, matching the
`python:3.12-slim-trixie` workspace base image. npm's vendor directory is named
`...-musl`; that is just a path, and a glibc binary runs there fine.
