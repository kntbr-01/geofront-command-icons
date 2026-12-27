# GEOFRONT Command — Icon Theme
**1.0.0 · kntbr-01**

An unofficial dark KDE Plasma 6 icon theme: graphite, green and amber. 190 application designs, 391 application SVG icon names and 621 total SVG files in Complete. [100 common applications](TOP100.md) is a curated list, not a statistical ranking.

![Preview](PREVIEW.png)

[Download the latest release](https://github.com/kntbr-01/geofront-command-icons/releases/latest) · [Offline gallery (EN)](Gallery_EN.html) · [Español](README.es.md) · [Application catalog](CATALOG.csv)

## Editions
- **Applications:** application icons only, with Breeze Dark, Breeze and hicolor fallbacks.
- **Complete:** application icons plus standard folders, devices, basic file types and common audio, battery, network and other status icons. Uncovered icons inherit the base theme.
- No game-specific icon names are replaced. Launchers sometimes share names (Steam / Wine); shortcuts using those shared names can change as well. No system files, desktop launchers, permissions or original icons are modified.

## Install / restore
In KDE Plasma 6, open System Settings → Colors & Themes → Icons → Install from File. Select the tar.gz for either edition, choose the new icon theme, and Apply. Both editions work independently. Keep the archive as a backup. Revert by selecting the previous theme. Folders with custom absolute icon paths are not changed.

Apps that use absolute icon paths, app-provided pixmaps (including some system tray entries), or unidentified icon names may retain their original icons. Flatpak and sandboxed apps may supply their own icon. This is optimized for dark desktops, not a replacement for every Breeze icon. Both editions were installed and visually checked by the author in CachyOS with KDE Plasma 6. The Complete edition was reinstalled from the corrected RC2 archive and new standard folders displayed correctly in Dolphin. Applications was also installed and checked. Some app-provided tray icons retain their original appearance. This release preserves all validated RC2 SVGs byte-for-byte.

## Validation / icon requests
Pilot 0.1.1 was visually tested on CachyOS/Plasma 6; this release preserves the 117 pilot SVG files byte-for-byte, and both editions were checked using Qt icon lookup and SVG rendering. This does not constitute end-to-end testing for every app or status. To request an icon, [open an icon request](https://github.com/kntbr-01/geofront-command-icons/issues/new/choose); include app name, `Icon=` identifier, install method and distro. Avoid personal paths.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/kntbr01)

## License / trademarks
Independent AI-assisted artwork directed by kntbr-01. The SVGs are newly made for this theme, including stylized interpretations of familiar visual motifs. No third-party logo artwork or application binaries are bundled. All third-party trademarks and names remain the property of their respective owners; no endorsement or affiliation. Original contributions are licensed under [CC BY 4.0](LICENSE.md), to the extent of applicable rights. No rights in third-party trademarks or other protected materials are granted.

## Related projects
- [GEOFRONT Folder Studio](https://github.com/kntbr-01/geofront-folder-studio) — personalize individual folders.
- [GEOFRONT Folder Collections](https://github.com/kntbr-01/geofront-folder-collections) — independent folder icon collection.
