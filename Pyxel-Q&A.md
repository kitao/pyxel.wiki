[![Downloads](https://static.pepy.tech/personalized-badge/pyxel?period=total&units=international_system&left_color=grey&right_color=blue&left_text=PyPI%20downloads)](https://pypi.org/project/pyxel/)
[![GitHub Repo stars](https://img.shields.io/github/stars/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub forks](https://img.shields.io/github/forks/kitao/pyxel?style=social)](https://github.com/kitao/pyxel)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/kitao?label=Sponsor%20me&logo=github%20sponsors&style=social)](https://github.com/sponsors/kitao)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H2H27VDKD)

## How to Install

<details>
<summary>Which version should I install, the packaged version or the standalone version?</summary>

If you already have Python installed and have used the pip command to install Python packages, then the packaged version is recommended. If you have never installed Python before, I recommend that you start with the standalone version.
</details>

<details>
<summary>Is it possible to import the standalone version as an extension module from Python?</summary>

You can do this by setting the environment variable PYTHONPATH to the path output by `pyxel module_search_path`. If you don't know what this means, I recommend that you uninstall the standalone version and install the packaged version.
</details>

## How to Migrate to a New Version

<details>
<summary>What should I change to make my previous Pyxel code compatible with version 1.5+?</summary>

Please make the following changes:
- Rename the `caption` option of `init` to `title`
- Remove the `scale` option of `init`. The scale of the screen will be adjusted automatically.
- Remove the `palette` option of `init`. You can modify the palette colors with the `colors` array after initialization.
- Remove the `fullscreen` option of `init`. You can toggle fullscreen with the `fullscreen` function after initialization.
- Rename the key name according to [this](https://github.com/kitao/pyxel/blob/main/pyxel/__init__.pyi) if an undefined error occurs
- Rename the `get` and `set` of the `Image` and `Tilemap` classes to `pget` and `pset`, respectively
- Multiply the `u`, `v`, `w`, and `h` of `bltm` by 8. Because `bltm` can operate in pixel units now.
- Renamed the members and methods of the `Sound` and `Music` classes according to the new names
</details>

<details>
<summary>I can't use the pyxeleditor command in version 1.5+.</summary>

From version 1.5, Pyxel's tools are integrated into the `pyxel` command. You can use the resource editor with `pyxel edit [PYXEL_RESOURCE_FILE]`.
</details>

## How to Learn Pyxel

<details>
<summary>Where do I start to learn Pyxel?</summary>

I suggest you try to understand it by playing around with Pyxel's example code. Try 01, 05, 03, 04, 02 in that order.
</details>

<details>
<summary>Are there any books on Pyxel?</summary>

There are two books in Japanese, though not written by the developer of Pyxel. There is no English version. I'm sure there will be more Pyxel books in the future, including English versions!
</details>

## How to Distribute Pyxel Apps

<details>
<summary>Is it possible to convert a Pyxel app into a standalone exe file?</summary>

For Windows, you can do it with [Nuitka](https://nuitka.net/).

First, install required tools:
```
pip install nuitka zstandard
```

Then, make an exe file with nuitka command:
```
nuitka --standalone --onefile --windows-disable-console --include-data-dir=path/to/assets=assets pyxel_app.py
```

See the [Nuitka manual](https://nuitka.net/doc/user-manual.html) for more details.
</details>

## API Specifications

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

Yes, you can use it without the developer's permission, as long as you follow the MIT License and indicate the copyright somewhere. However, I would be grateful if you would consider sponsoring Pyxel!
</details>