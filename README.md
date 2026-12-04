# homelab-containers — one build engine for every edge device

Alpine-based images for the odd little computers in my homelab, all built the
same way: a `Containerfile` + rootless podman (cross-arch via qemu binfmt),
one directory per target, `just build/deploy/image <target>`. The interesting
part is that the *outputs* differ — the same engine feeds a systemd-nspawn
rootfs, an OCI image, and a flashable SD card:

| Target | Arch | Output | Runs as |
|---|---|---|---|
| `caddy` | aarch64 | published only — registry image + rootfs tar, digest-pinned by its consumer | systemd-nspawn container on a UniFi UDM-SE gateway |
| `adguard` | aarch64 | published only — registry image + rootfs tar, digest-pinned by its consumer | systemd-nspawn container on the same gateway; whole-house DNS |
| `zerotier` | aarch64 | published only — registry image + rootfs tar, digest-pinned by its consumer | host-networked systemd-nspawn container on the same gateway; runs `zerotier-one` (built from source — no musl package exists) terminating the ZeroTier overlay |
| `otbr` | arm/v6 | OCI image → `podman save \| ssh podman load` | podman container on a Raspberry Pi 1 B Thread border router (upstream ot-br-posix doesn't ship armv6 images, so this builds from source on Alpine + s6-overlay) |
| `rpi-host` | arm/v6 | A/B slot (root + kernel files) for online updates, and a full SD card image for a first flash; assembled rootless | the Raspberry Pi itself (Alpine sys-mode, OpenRC) |

## Design notes

- **Image vs state.** Images carry software only. Everything that makes a
  device *that* device — ssh host keys, DNS state, Thread network data,
  tokens — lives outside the image, on a `/data` bind mount on the gateway
  and a `/data` partition on the Pi. Only the Pi's first-flash card image
  embeds it, from a backup of the live device's `/data` in the gitignored
  `build/`. **No secrets in this repo or its history.**
- **The gateway's images are published, not deployed from here.** CI
  publishes the nspawn targets (caddy, adguard, zerotier) as a registry image
  and a rootfs tar; their consumer pins the published digest and the device
  pulls it.
- **The Pi updates online, A/B, with automatic fallback.** A slot is a root
  partition plus its own kernel files (selected by the firmware's
  `os_prefix`); device state lives on a separate `/data` partition, so slots
  are stateless and build without the device. `just deploy rpi-host` stages
  the spare slot over ssh and boots it once through the firmware's one-shot
  boot partition (`reboot 2`): until the deploy health-checks and commits
  it, any reset — panic, hardware watchdog, power loss — returns to the
  committed slot. Only the first flash of a card touches hardware.
- **Version pins in one place.** `versions.env` pins ALPINE_VERSION /
  S6_OVERLAY_VERSION for every target (the top-level Justfile exports them);
  app versions pin in each target's Justfile. Upgrades are a bump + a
  per-target rebuild, staged low-risk-first.
- **Shared pieces.** `shared/install-s6.sh` installs s6-overlay in any
  Containerfile via `--build-context shared=../shared`; s6-overlay is the
  init in every container image (`/init`, copied to `/sbin/init` so
  `systemd-nspawn --boot` finds it). Emulated builds stay tolerable through
  layer caching plus `--mount=type=cache` ccache/npm mounts (see otbr).

## Hard-won lessons (a.k.a. why some of this looks paranoid)

- **Never use `podman build --output type=tar`.** With a warm layer cache it
  can silently emit tars missing whole layers' contents — down to every
  busybox symlink — while the image itself is fine. Every build recipe tags
  the image and flattens it with `podman create` + `podman export` instead.
- The exported tar also drops xattrs/file capabilities (fine while services
  run as root in these containers; revisit before relying on file caps).
- **s6-rc oneshot `up` files are parsed by execlineb, not a shell.** Quoting
  and multi-command shell syntax misparse silently; keep `up` a single path
  to a real script.
- **nspawn + s6-overlay needs `KillSignal=SIGKILL` and
  `S6_KILL_GRACETIME=0`** in the `.nspawn` unit, or stops leave stale
  s6-supervise processes that wedge the unit cgroup (219/CGROUP on the next
  start).
- podman healthchecks don't run on non-systemd hosts (no timer to fire
  them); a container can sit in "(starting)" forever and be perfectly fine.

## Published artifacts

Every push to `main` publishes the three gateway estate targets (`caddy`,
`adguard`, `zerotier`) as registry images at
`ghcr.io/aetf/homelab-containers/<target>`, from one build and under one run
number, tagged with the run number and with `sha-<commit>`, and carrying the
commit as `org.opencontainers.image.revision`. A tag plus a digest is an
identity a consumer's renovate maintains by itself, and the job summary prints
each member's pin.

A published reference never changes content: a tag already in the registry is
never pushed over — builds here are not bit-reproducible, so publishing one
commit twice must not change what its commit tag resolves to. `adguard` serves
both resolver instances, so the estate's four members pin three images between
them. The consumer is the kluster physical stack, which delivers the bytes to
the gateway itself, so the estate targets have no deploy recipe here.
`otbr` and `rpi-host` are not estate members and stay deploy-manual.

## Deployment config lives elsewhere

This repo owns what is *inside* the images. How the gateway runs them — the
`.nspawn` units, the boot-time restore, the drift check — is declared by the
kluster `physical` stack (its `docs/physical/gateway.md` §1).
