# <img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/assets/pyxel_logo_152x64.png">

[ [English](https://github.com/kitao/pyxel/blob/master/README.md) | [日本語](https://github.com/kitao/pyxel/blob/master/README.ja.md) | [Other Languages](https://github.com/kitao/pyxel/wiki) ]

**Pyxel** - это движок для ретро-игр на Python.

Благодаря простым спецификациям, движок позволяет легко создавать игры в стиле пиксель-арт, как на старых консолях, в которых было возможно лишь отображение шестнадцати цветов и воспроизведение только четырёх звуков.

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/examples/01_hello_pyxel.py" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/01_hello_pyxel.gif" width="48%">
</a>

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/examples/02_jump_game.py" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/02_jump_game.gif" width="48%">
</a>

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/examples/03_draw_api.py" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/03_draw_api.gif" width="48%">
</a>

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/examples/04_sound_api.py" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/04_sound_api.gif" width="48%">
</a>

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/editor/screenshots/image_tilemap_editor.gif" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/image_tilemap_editor.gif" width="48%">
</a>

<a href="https://github.com/kitao/pyxel/blob/master/pyxel/editor/screenshots/sound_music_editor.gif" target="_blank">
<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/sound_music_editor.gif" width="48%">
</a>

The specifications of the gaming console, APIs, and palettes of Pyxel are referring to awesome [PICO-8](https://www.lexaloffle.com/pico-8.php) and [TIC-80](https://tic.computer/).

Pyxel - бесплатный проект с открытым исходным кодом. Давайте вместе делать ретро-игры с помощью Pyxel!

## Характеристики

- Поддерживает Windows, Mac и Linux
- Исходный код пишется на Python3
- Палитра из 16-ти цветов
- 3 набора спрайтов размером 256x256
- 8 тайлсетов размером 256x256
- 4 аудиоканала с 64 настраиваемыми звуками
- 8 дорожек для фоновой музыки, которые могут комбинировать звуки
- Ввод с помощью клавиатуры, мыши и джойстика
- Редактор изображений и звуков

### Цветовая палитра

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/05_color_palette.png">

## Установка

### Windows

После установки [Python3](https://www.python.org/) (версия 3.7 или выше), выполните следующую команду для установки Pyxel:

```sh
pip install pyxel
```

### Mac

После установки [Python3](https://www.python.org/) (версия 3.7 или выше) и[SDL2](https://www.libsdl.org/), установите Pyxel с помощью pip.

Если вы используете менеджер пакетов [Homebrew](https://brew.sh/) , вы можете использовать следующие команды:

```sh
brew install python3 sdl2 sdl2_image
pip3 install pyxel
```

### Linux

Установите [Python3](https://www.python.org/) (версия 3.7 или выше) и требуемые пакеты в порядке, который зависит от вашего дистрибутива.

**Ubuntu:**

```sh
sudo apt install python3 python3-pip libsdl2-dev libsdl2-image-dev
sudo pip3 install pyxel
```

### Если установка прошла неудачно

Возможно произошел сбой установки Pyxel из-за кэша pip. В этом случае попробуйте выполнить команду `pip` со следующей опцией.

**Windows:**

```sh
pip install --no-cache-dir --ignore-installed pyxel
```

**Mac:**

```sh
pip3 install --no-cache-dir --ignore-installed pyxel
```

**Linux:**

```sh
sudo pip3 install --no-cache-dir --ignore-installed pyxel
```

### Установка примеров

После установки Pyxel, примеры Pyxel могут быть скопированы в текущую директорию с помощью команды:

```sh
install_pyxel_examples
```

Примеры запускаются как обычные файлы с кодом Python:

**Windows:**

```sh
cd pyxel_examples
python 01_hello_pyxel.py
```

**Mac / Linux:**

```sh
cd pyxel_examples
python3 01_hello_pyxel.py
```

## Как пользоваться

### Создание приложения Pyxel

После импорта модуля Pyxel в ваш код на Python, задайте размер окна с помощью функции `init`, затем запустите приложение с помощью функции `run`.

```python
import pyxel

pyxel.init(160, 120)

def update():
    if pyxel.btnp(pyxel.KEY_Q):
        pyxel.quit()

def draw():
    pyxel.cls(0)
    pyxel.rect(10, 10, 20, 20, 11)

pyxel.run(update, draw)
```

Аргументы функции `run` - функция `update`, выполняющаяся на каждом кадре и функция `draw`, которая рисует экран по необходимости.

В реальных приложениях рекомендуется обернуть код Pyxel в класс, как показано ниже:

```python
import pyxel

class App:
    def __init__(self):
        pyxel.init(160, 120)
        self.x = 0
        pyxel.run(self.update, self.draw)

    def update(self):
        self.x = (self.x + 1) % pyxel.width

    def draw(self):
        pyxel.cls(0)
        pyxel.rect(self.x, 0, 8, 8, 9)

App()
```

### Особые клавиши

Следующие специальные элементы управления могут быть выполнены во время работы приложения Pyxel:

- `Esc`<br>
Выход из приложения
- `Alt(Option)+1`<br>
Сохранить скриншот на рабочий стол
- `Alt(Option)+2`<br>
Сбросить время начала записи видео с экрана
- `Alt(Option)+3`<br>
Сохраните снимок экрана (gif) на рабочий стол (длительность - до 30 секунд)
- `Alt(Option)+0`<br>
Показать статистику производительности (количество кадров в секунду, скорость обновления экрана и т.п.)
- `Alt(Option)+Enter`<br>
Включить полноэкранный режим

### Редактор Pyxel

С помощью встроенного редактора Pyxel можно создавать изображения и звуки, а затем использовать их в приложениях Pyxel.

Редактор Pyxel запускается с помощью следующей команды:

```sh
pyxeleditor [pyxel_resource_file]
```
Если указан файл ресурсов Pyxel (.pyxres), то он загружается, а если не указан, то создается новый файл с указанным именем.

Если название файла не оказано, то задаётся стандартное название - `my_resource.pyxres`.

После запуска редактора Pyxel файл можно изменить, перетащив мышкой другой файл.

Созданный файл ресурсов может быть загружен с помощью функции `load`.

Редактор Pyxel имеет следующие режимы редактирования.

**Редактирование изображений:**

Режим редактирования спрайтов.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/image_editor.gif">

Перетаскивая файл png на редактор изображений, спрайт можно загрузить в текущий выбранный набор спрайтов.

**Редактор карты:**

Режим редактирования карты, в котором спрайты располагаются в виде мозаики.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/tilemap_editor.gif">

**Редактор звуков:**

Режим редактирования звуков.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/sound_editor.gif">

**Редактор музыки:**

Режим редактирования фоновой музыки, в котором звуки расположены в порядке воспроизведения.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/music_editor.gif">

### Другие способы создания ресурсов

Тайлсеты и карты могут быть созданы следующим путём:

- Создайте изображение из списка строк с помощью функции `Image.set` или `Tilemap.set`
- Загрузить png файл в палитру Pyxel с помощью функции `Image.load`

Так как Pyxel использует ту же палитру, что и [PICO-8](https://www.lexaloffle.com/pico-8.php), при создании png изображений для Pyxel рекомендуется использовать [Aseprite](https://www.aseprite.org/) в режиме палитры PICO-8.

Звуки быть созданы следующим путём:

- Создайте звук из строк с помощью функции `Sound.set` или` Music.set`

Пожалуйста, обратитесь к справочнику по API для примеров использования этих функций.

## Справочник по API

### System

- `width`, `height`<br>
Ширина и высота экрана

- `frame_count`<br>
Количество прошедших кадров

- `init(width, height, [caption], [scale], [palette], [fps], [border_width], [border_color])`<br>
Инициализация приложения Pyxel с размером экрана (`width`, `height`). Максимальная ширина и высота экрана - 256<br>
Также можно указать заголовок окна с помощью `caption`, масштабирование с помощью` scale`, цвет палитры с помощью `palette`, частоту кадров с помощью `fps`, а также ширину и цвет поля вне экрана с помощью `border_width` и `border_color`. `palette` принимает список из 16 элементов 24-битного цвета, а 'border_color` - 24-битного цвета

- `run(update, draw)`<br>
Запускает приложение Pyxel, вызывает функцию `update` каждый кадр и функцию` draw` для отрисовки

- `quit()`<br>
Завершает приложение Pyxel в конце текущего кадра

- `flip()`<br>
Принудительное рисование (не используйте в обычных приложениях)

### Ресурсы

- `save(filename)`<br>
Сохраняет файл ресурсов (.pyxres) в каталог приложения

- `load(filename)`<br>
Загружает файл ресурсов (.pyxres) из каталога приложения

### Ввод
- `mouse_x`, `mouse_y`<br>
Текущая позиция указателя мыши

- `btn(key)`<br>
Возвращает `True` если клавиша `key` нажата, в противном случае возвращает `False` ([key definition list](https://github.com/kitao/pyxel/blob/master/pyxel/constants.py))

- `btnp(key, [hold], [period])`<br>
Возвращает `True` если клавиша `key` нажата в текущем кадре, в противном случае возвращает `False`. Когда заданы `hold` и `period`, `True` вернётся в интервал `period` когда клавиша `key` нажата более чем `hold` кадров

- `btnr(key)`<br>
Возвращает `True` если клавиша `key` отпущена в этом кадре, в противном случае возвращает `False`

- `mouse(visible)`<br>
Если `visible` `True`, делаем видимым курсор мыши. Если `False`, то скрывает курсор мыши. Позиция курсора обновляется, даже когда он невидим

### Графика

- `image(img, [system])`<br>
Operate the image bank `img`(0-2) (see the Image class). If `system` is `True`, the image bank for system can be accessed. 3 is for the font and resource editor. 4 is for the display screen<br>
e.g. `pyxel.image(0).load(0, 0, "title.png")`

- `tilemap(tm)`<br>
Operate the tilemap `tm`(0-7) (see the Tilemap class)

- `clip(x, y, w, h)`<br>
Set the drawing area of the screen from (`x`, `y`) to width `w` and height `h`. Reset the drawing area to full screen with `clip()`

- `pal(col1, col2)`<br>
Replace color `col1` with `col2` at drawing. `pal()` to reset to the initial palette

- `cls(col)`<br>
Clear screen with color `col`

- `pix(x, y, col)`<br>
Draw a pixel of color `col` at (`x`, `y`)

- `line(x1, y1, x2, y2, col)`<br>
Draw a line of color `col` from (`x1`, `y1`) to (`x2`, `y2`)

- `rect(x, y, w, h, col)`<br>
Draw a rectangle of width `w`, height `h` and color `col` from (`x`, `y`)

- `rectb(x, y, w, h, col)`<br>
Draw the outline of a rectangle of width `w`, height `h` and color `col` from (`x`, `y`)

- `circ(x, y, r, col)`<br>
Draw a circle of radius `r` and color `col` at (`x`, `y`)

- `circb(x, y, r, col)`<br>
Draw the outline of a circle of radius `r` and color `col` at (`x`, `y`)

- `blt(x, y, img, u, v, w, h, [colkey])`<br>
Copy the region of size (`w`, `h`) from (`u`, `v`) of the image bank `img`(0-2) to (`x`, `y`). If negative value is set for `w` and/or `h`, it will reverse horizontally and/or vertically. If `colkey` is specified, treated as transparent color

- `bltm(x, y, tm, u, v, w, h, [colkey])`<br>
Draw the tilemap `tm`(0-7) to (`x`, `y`) according to the tile information of size (`w`, `h`) from (`u`, `v`). If `colkey` is specified, treated as transparent color. A tile of the tilemap is drawn with a size of 8x8, and if the tile number is 0, indicates the region (0, 0)-(7, 7) of the image bank, if 1, indicates (8, 0)-(15, 0)

- `text(x, y, s, col)`<br>
Draw a string `s` of color `col` at (`x`, `y`)

### Audio

- `sound(snd, [system])`<br>
Operate the sound `snd`(0-63) (see the Sound class). If `system` is `True`, the sound 64 for system can be accessed<br>
e.g. `pyxel.sound(0).speed = 60`

- `music(msc)`<br>
Operate the music `msc`(0-7) (see the Music class)

- `play_pos(ch)`<br>
Get the sound playback position of channel `ch`. The 100's and 1000's indicate the sound number and the 1's and 10's indicate the note number. When playback is stopped, return `-1`

- `play(ch, snd, loop=False)`<br>
Play the sound `snd`(0-63) on channel `ch`(0-3). Play in order when `snd` is a list

- `playm(msc, loop=False)`<br>
Play the music `msc`(0-7)

- `stop([ch])`<br>
Stop playback of all channels. If `ch`(0-3) is specified, stop the corresponding channel only

### Image Class

- `width`, `height`<br>
The width and height of the image

- `data`<br>
The data of the image (NumPy array)

- `get(x, y)`<br>
Retrieve the data of the image at (`x`, `y`)

- `set(x, y, data)`<br>
Set the data of the image at (`x`, `y`) by a value or a list of strings<br>
e.g. `pyxel.image(0).set(10, 10, ["1234", "5678", "9abc", "defg"])`

- `load(x, y, filename)`<br>
Read the png image from the directory of the execution script at (`x`, `y`)

- `copy(x, y, img, u, v, w, h)`<br>
Copy the region of size (`w`, `h`) from (`u`, `v`) of the image bank `img`(0-2) to (`x`, `y`)

### Tilemap Class

- `width`, `height`<br># 
The width and height of the tilemap

- `data`<br>
The data of the tilemap (NumPy array)

- `refimg`<br>
The image bank referenced by the tilemap

- `get(x, y)`<br>
Retrieve the data of the tilemap at (`x`, `y`)

- `set(x, y, data)`<br>
Set the data of the tilemap at (`x`, `y`) by a value or a list of strings.<br>
e.g. `pyxel.tilemap(0).set(0, 0, ["000102", "202122", "a0a1a2", "b0b1b2"])`

- `copy(x, y, tm, u, v, w, h)`<br>
Copy the region of size (`w`, `h`) from (`u`, `v`) of the tilemap `tm`(0-7) to (`x`, `y`)

### Sound Class

- `note`<br>
List of note(0-127) (33 = 'A2' = 440Hz)

- `tone`<br>
List of tone(0:Triangle / 1:Square / 2:Pulse / 3:Noise)

- `volume`<br>
List of volume(0-7)

- `effect`<br>
List of effects(0:None / 1:Slide / 2:Vibrato / 3:FadeOut)

- `speed`<br>
The length of one note(120 = 1 second per tone)

- `set(note, tone, volume, effect, speed)`<br>
Set a note, tone, volume, and effect with a string. If the tone, volume, and effect length are shorter than the note, it is repeated from the beginning

- `set_note(note)`<br>
Set the note with a string made of 'CDEFGAB'+'#-'+'0123' or 'R'. Case-insensitive and whitespace is ignored<br>
e.g. `pyxel.sound(0).set_note("G2B-2D3R RF3F3F3")`

- `set_tone(tone)`<br>
Set the tone with a string made of 'TSPN'. Case-insensitive and whitespace is ignored<br>
e.g. `pyxel.sound(0).set_tone("TTSS PPPN")`

- `set_volume(volume)`<br>
Set the volume with a string made of '01234567'. Case-insensitive and whitespace is ignored<br>
e.g. `pyxel.sound(0).set_volume("7777 7531")`

- `set_effect(effect)`<br>
Set the effect with a string made of 'NSVF'. Case-insensitive and whitespace is ignored<br>
e.g. `pyxel.sound(0).set_effect("NFNF NVVS")`

### Music Class

- `ch0`<br>
List of sound(0-63) play on channel 0

- `ch1`<br>
List of sound(0-63) play on channel 1

- `ch2`<br>
List of sound(0-63) play on channel 2

- `ch3`<br>
List of sound(0-63) play on channel 3

- `set(ch0, ch1, ch2, ch3)`<br>
Set the list of sound(0-63) of all channels<br>
e.g. `pyxel.music(0).set([0, 1], [2, 3], [4], [])`

- `set_ch0(data)`<br>
Set the list of sound(0-63) of channel 0

- `set_ch1(data)`<br>
Set the list of sound(0-63) of channel 1

- `set_ch2(data)`<br>
Set the list of sound(0-63) of channel 2

- `set_ch3(data)`<br>
Set the list of sound(0-63) of channel 3

## How to Contribute

### Submitting an issue

Use the [issue tracker](https://github.com/kitao/pyxel/issues) to submit bug reports and feature/enhancement requests.
Before submitting a new issue, search the issue tracker to ensure that there is no similar open issue.

When submitting a report, select the appropriate template from [this link](https://github.com/kitao/pyxel/issues/new/choose).

### Manual testing

Anyone manually testing the code and reporting bugs or suggestions for enhancements in the issue tracker are very welcome!

### Submitting a pull request

Patches/fixes are accepted in form of pull requests (PRs). Make sure the issue the pull request addresses is open in the issue tracker.

Submitted pull request is deemed to have agreed to publish under [MIT license](https://github.com/kitao/pyxel/blob/master/LICENSE).

## Other Information

- [Wiki](https://github.com/kitao/pyxel/wiki)
- [Subreddit](https://www.reddit.com/r/pyxel/)

## License

Pyxel is under [MIT license](http://en.wikipedia.org/wiki/MIT_License). It can be reused within proprietary software provided that all copies of the licensed software include a copy of the MIT License terms and the copyright notice.

Pyxel uses the following libraries:

- [SDL2](https://www.libsdl.org/) - [zlib License](https://www.zlib.net/zlib_license.html)
- [NumPy](https://www.numpy.org/) - [BSD License](https://www.numpy.org/license.html#license)
- [gif-h](https://github.com/ginsweater/gif-h) - [Unlicense](https://github.com/ginsweater/gif-h/blob/master/LICENSE)
- [miniz-cpp](https://github.com/tfussell/miniz-cpp) - [MIT License](https://github.com/tfussell/miniz-cpp/blob/master/LICENSE.md)
