# pkg-menta-plymouth (Menta Linux)

Debian packaging of the [Orbit Plane](https://github.com/KeremSoke/menta-plymouth)
Plymouth boot splash theme (a planet with a MATE-inspired orbiting triangle).

- Source package `menta-plymouth`, binary `plymouth-theme-orbit-plane` (`Architecture: all`,
  depends on `plymouth`).
- Upstream has no releases yet, so the version is `0+git<date>.<commit>-<rev>menta<N>`
  (currently `0+git20261118.70a9da4-1menta1`). CI downloads that exact commit as a tarball
  from GitHub and uses it as the orig tarball. To update: change date/commit in `debian/changelog`.
- Only the `orbit-plane/` theme directory is installed to `/usr/share/plymouth/themes/`
  (preview images and `generate_frames.py` are not shipped).
- postinst: registers the theme with `update-alternatives` as `default.plymouth` (priority 100),
  on first install runs `plymouth-set-default-theme orbit-plane` unless
  `/etc/plymouth/plymouthd.conf` already sets a `Theme`, then runs `update-initramfs -u -k all`
  (as Debian's own theme packages do). prerm/postrm undo this.
  Note: Debian's plymouth selects the theme via `plymouthd.conf`; `default.plymouth` is only a fallback.
- CI: matrix `[unstable, trixie]`; no Menta build dependencies. Pushes to `master` publish the
  rolling `latest` (unstable) / `latest-trixie` releases; `menta/*` tags publish versioned ones.
