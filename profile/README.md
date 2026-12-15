![VIKUS Viewer](https://vikusviewer.org/assets/teaser.jpg)

# VIKUS Viewer

**VIKUS Viewer** is an open-source, web-based visualization system for exploring large cultural collections. It arranges thousands of images on a dynamic canvas, reveals thematic and temporal patterns, and gives rapid access to high-resolution imagery, from the overview down to a single object.

It is a static web app with no server-side logic, so a collection stays online for the long term on any ordinary web server.

🌐 [vikusviewer.org](https://vikusviewer.org)

## Repositories

| Repository | What it is |
| --- | --- |
| [vikus-viewer](https://github.com/vikusviewer/vikus-viewer) | The viewer itself: HTML, CSS and JavaScript |
| [vikus-viewer-script](https://github.com/vikusviewer/vikus-viewer-script) | Prepares your images: sprites, textures and similarity layouts |
| [vikus-IIIF-generator](https://github.com/vikusviewer/vikus-IIIF-generator) | Builds a viewer from IIIF collections |
| [vikus-viewer-data](https://github.com/vikusviewer/vikus-viewer-data) | Example data and configurations to start from |

## Get started

1. Prepare your images with [vikus-viewer-script](https://github.com/vikusviewer/vikus-viewer-script).
2. Describe your collection in `config.json`, `data.csv`, `timeline.csv` and `info.md`. The [example data](https://github.com/vikusviewer/vikus-viewer-data) shows how.
3. Put the [viewer](https://github.com/vikusviewer/vikus-viewer) and your data on a web server.

The full documentation is in the [vikus-viewer README](https://github.com/vikusviewer/vikus-viewer#readme).

## Get involved

- **Questions, ideas and your own projects:** join the [discussions](https://github.com/orgs/vikusviewer/discussions).
- **Bugs:** open an issue in the relevant repository.
- **Contributing:** see our [contributing guide](https://github.com/vikusviewer/.github/blob/main/CONTRIBUTING.md).
- **Using VIKUS Viewer in your institution, or want to support its development?** Write to [hello@vikusviewer.org](mailto:hello@vikusviewer.org).

## About

VIKUS Viewer was created by [Christopher Pietsch](https://github.com/cpietsch) and originally developed at the Urban Complexity Lab of the University of Applied Sciences Potsdam (FH Potsdam). It is now maintained as an independent open-source project and released under the MIT License.
