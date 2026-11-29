# cresoedit-addons

Signed extension packages and the authenticated catalog for [CresoEdit](https://github.com/cresohq/cresoedit).

- Branch `addon-catalog` hosts `catalog-v2.json` (Ed25519-signed envelope, payload schema `1`).
- GitHub Releases hold the ZIP assets (`addon-<id>-v<version>`).
- Publish via **Actions → Publish Extension** (needs `CRESO_ADDON_PRIVATE_KEY` and `CRESO_ADDON_PUBLIC_KEY`).

Packages are built from reviewed `cresohq/cresoedit` source; this repository only stores artifacts and the catalog.
