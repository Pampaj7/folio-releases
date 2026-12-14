# .github/workflows

- `ipa.yml` — "iPad build": started by `scripts/release.sh` in the private Pampaj7/folio. Checks out a commit of that repo with a read-only deploy key (secret `FOLIO_SOURCE_KEY`),
  runs `packaging/ios/bundle.sh` on a macOS runner (free here because this repo is public) and
  uploads `Folio-<version>-unsigned.ipa` as the artifact `folio-ipa`. The build log never reaches
  the public run log, only error headlines on failure.

Sibling at the repo root: `README.md` (user-facing install/update instructions), `icon.png`
(the SideStore source's icon).
