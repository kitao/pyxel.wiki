[![GitHub Repo stars](https://img.shields.io/github/stars/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub forks](https://img.shields.io/github/forks/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/kitao?label=Sponsor%20me&logo=github%20sponsors&style=social)](https://github.com/sponsors/kitao)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H2H27VDKD)

<details>
<summary>What is the difference between the update and draw functions?</summary>

Pyxel calls the `update` function every frame, but the `draw` function may be skipped when the load is high. By doing this, Pyxel achieves smooth animation regardless of load.
</details>

<details>
<summary>What should I change to make my previous Pyxel code compatible with version 1.5?</summary>

- Rename the `caption` option of `init` to `title`
- Remove the `scale` option of `init`
- Rename the key name according to [this](https://github.com/kitao/pyxel/blob/main/pyxel/__init__.pyi) if an undefined error occurs
- Rename the `get` and `set` of the `Image` and `Tilemap` to `pget` and `pset`
- Multiply the `u`, `v`, `w`, and `h` of `bltm` by 8. Because `bltm` can operate in pixel units now.
</details>