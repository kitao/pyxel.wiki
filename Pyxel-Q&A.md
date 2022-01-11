[![GitHub Repo stars](https://img.shields.io/github/stars/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub forks](https://img.shields.io/github/forks/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/kitao?label=Sponsor%20me&logo=github%20sponsors&style=social)](https://github.com/sponsors/kitao)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H2H27VDKD)

## How to Install

## How to Immigrate to a New Version

<details>
<summary>What should I change to make my previous Pyxel code compatible with version 1.5+?</summary>

Please make the following changes:
- Rename the `caption` option of `init` to `title`
- Remove the `scale` option of `init`. The scale of the screen will be adjusted automatically.
- Rename the key name according to [this](https://github.com/kitao/pyxel/blob/main/pyxel/__init__.pyi) if an undefined error occurs
- Rename the `get` and `set` of the `Image` and `Tilemap` classes to `pget` and `pset`, respectively
- Multiply the `u`, `v`, `w`, and `h` of `bltm` by 8. Because `bltm` can operate in pixel units now.
- Renamed the members and methods of the `Sound` and `Music` classes according to the new names
</details>

<details>
<summary>I can't use the pyxeleditor command in version 1.5+.</summary>

From version 1.5, Pyxel's tools are integrated into the `pyxel` command. You can use the resource editor with `pyxel edit [PYXEL_RESOURCE_FILE]`.
</details>

## How to Use the APIs

<details>
<summary>What is the difference between the update and draw functions?</summary>

Pyxel calls the update function every frame, but the draw function may be skipped if the processing grace time is not sufficient. By doing this, Pyxel achieves smooth animation regardless of the rendering load and interrupt handling.
</details>

## Future Development Plans

<details>
<summary>What features do you plan to add to Pyxel in the future?</summary>

For now, I am planning to add the following features:
- Web browser version support
- Official support for ARM Linux, including Raspberry Pi
- Additional expandability of tone and number of simultaneous sounds
- Enhancements to the resource editor, especially the sound editor
- Python and Pyxel tutorials for kids
</details>

## Licensing and Sponsorship

<details>
<summary>Can I use Pyxel for commercial purposes without asking for permission?</summary>

Yes, you can use it without the developer's permission, as long as you follow the MIT Lisence and indicate the copyright somewhere. However, I would be grateful if you would consider sponsoring Pyxel!
</details>
