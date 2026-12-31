# Profile banners

The dark and light PNG banners are rendered from the corresponding SVG files in this directory. Both use the existing Bonkverse logo from `Bonkverse/ui/img/logo.png` (blob `0d3fbc3dfb69079b1a2e44bd79c7eadd03f9c2d0`) and colors from the shared design system.

To rebuild after editing the SVGs, use Inkscape:

```sh
for theme in dark light; do
  inkscape "banner-${theme}.svg" --export-type=png --export-filename="banner-${theme}.png"
done
```

The SVGs are self-contained. The profile displays the PNGs to keep the result consistent across GitHub clients. Keep the accessible image description in the profile README in sync with the banner.
