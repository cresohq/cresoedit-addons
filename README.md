# cresoedit-addons

Signed extension packages and the authenticated catalog for [CresoEdit](https://github.com/cresohq/cresoedit).

- Branch `addon-catalog` hosts `catalog-v2.json` (Ed25519-signed envelope, payload schema `1`).
- GitHub Releases hold the ZIP assets (`addon-<id>-v<version>`).
- `submissions/<id>.toml` names the repository and the reviewed commit of each extension. Merging a changed commit builds, signs, and publishes it. [Submit your own](submissions/README.md).
- Language packs, and manual reruns: **Actions → Publish Extension**.

This repository stores only the submissions, the packages, and the catalog. CresoEdit's own extensions are built from [`cresohq/cresoedit-extensions`](https://github.com/cresohq/cresoedit-extensions), language packs from [`cresohq/cresoedit`](https://github.com/cresohq/cresoedit). Community extensions come from the repository of their author.

## License

The files in this repository and CresoEdit's own extensions (`creso.*`) are
licensed under the [GNU General Public License v3.0 or later](LICENSE), like
CresoEdit itself. Their source is the commit in `submissions/`; earlier versions
were built from [`cresohq/cresoedit`](https://github.com/cresohq/cresoedit).
Community extensions have the license of their author, which is published next to
each package.

Third-party code inside a package keeps its own license:

- Language packs contain Tree-sitter grammars and queries; each package ships
  their license files (`LICENSE`, `LICENSE-*`).
- The PDF Viewer links PDFium; its notices are published next to the package
  as `<id>-<version>-NOTICES.txt`.
