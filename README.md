<p align="center"><img src="https://raw.githubusercontent.com/syntopica/brand/main/preview.png" width="100%" alt="Overview of the Syntopica brand kit: logos, icons and colors"></p>

# Syntopica brand kit

**Logos, app icons, favicons and colors for [Syntopica](https://github.com/syntopica), ready to use.** Download the file you need. There is no build step.

The mark pairs converging lines in two separated halves, black on the left and terracotta on the right, with a lowercase serif name. Clone the repository and open [preview.html](preview.html) in a browser to see every asset. [LEEME.md](LEEME.md) is the original Spanish version of this page.

## Choose an asset

| Use | File or folder |
| --- | --- |
| Header on a light background | [Horizontal color SVG](logos/svg/syntopica-horizontal-color.svg) |
| Header on a dark background | [Horizontal inverse SVG](logos/svg/syntopica-horizontal-inverse.svg): white left half and name, terracotta right half |
| Scalable artwork or a different layout | [logos/svg/](logos/svg/): horizontal, stacked, wordmark and symbol; `-black`, `-white` and `-terracotta` for one color |
| Raster artwork with transparency | [logos/png/transparent/](logos/png/transparent/) |
| Logo with a built-in background | [logos/backgrounds/](logos/backgrounds/) |
| App icon | [icons/square/](icons/square/) for platforms that apply a mask; [rounded](icons/rounded/) or [transparent](icons/transparent/) variants otherwise |
| Browser tab | [favicons/favicon.svg](favicons/favicon.svg) adapts to the browser theme; [favicon.ico](favicons/favicon.ico) has an ivory background |
| Desktop app | [desktop/macos/](desktop/macos/) for ICNS; [desktop/windows/](desktop/windows/) for ICO |
| Web integration | [web-ready/README.md](web-ready/README.md): logos, favicons, touch icons and a sample manifest |

The color and inverse logos are transparent. Preserve proportions and leave space around the mark. SVG lettering is outlined and needs no font installation. Use the supplied small favicons rather than shrinking the full symbol. Assets are RGB for screens; print separations are not included.

## Palette

| Color | Hex |
| --- | --- |
| Ink (logo black) | `#252525` |
| Terracotta | `#AB6647` |
| White | `#FFFFFF` |
| Ivory | `#FAF8F4` |
| Fog | `#E8E5E0` |
| Sand | `#DDD4C8` |
| Charcoal | `#292929` |
| Black (background) | `#0C0C0C` |

Use [palette.css](palette.css) for CSS variables or [palette.json](palette.json) for color values. [assets.json](assets.json) lists graphic files, dimensions and SHA-256 hashes.

## Contributing

Follow the [contribution guide](https://github.com/syntopica/.github/blob/main/CONTRIBUTING.md). Open an issue if you need a format that the kit lacks.

## License

[MIT](LICENSE)
