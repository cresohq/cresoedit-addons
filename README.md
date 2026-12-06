# cresoedit-addons

Signed extension packages and the authenticated catalog for [CresoEdit](https://github.com/cresohq/cresoedit).

- Branch `addon-catalog` hosts `catalog-v2.json` (Ed25519-signed envelope, payload schema `1`).
- GitHub Releases hold the ZIP assets (`addon-<id>-v<version>`).
- Publish via **Actions → Publish Extension** (needs `CRESO_ADDON_PRIVATE_KEY` and `CRESO_ADDON_PUBLIC_KEY`).

Packages are built from reviewed `cresohq/cresoedit` source; this repository only stores artifacts and the catalog.

## License

The files in this repository and the native extension packages built from
`cresohq/cresoedit` (Color Picker, Image Editor, Joplin, PDF Viewer) are
licensed under the [GNU General Public License v3.0 or later](LICENSE), like
CresoEdit itself. Their source is the matching tagged commit of
[`cresohq/cresoedit`](https://github.com/cresohq/cresoedit).

Third-party code inside a package keeps its own license:

- Language packs contain Tree-sitter grammars and queries; each package ships
  their license files (`LICENSE`, `LICENSE-*`).
- The PDF Viewer links PDFium; its notices are published next to the package
  as `<id>-<version>-NOTICES.txt`.
