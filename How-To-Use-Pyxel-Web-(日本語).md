# Web版Pyxelの使用方法

Web版Pyxelは事前のインストール作業なしにPyxelアプリの制作や配布が可能です。

また作成したアプリは対応ブラウザ上であればPCだけでなくスマートフォンやタブレット上でも動作させることができます。

Pyxel Web向けのアプリケーション実行方法は３種類あります。

- Pyxel Web LauncherにGitHubリポジトリを指定する<br>
ssss作成したアプリがGitHub上で公開されている場合は、URLでリポジトリを指定するだけでWeb版として動かすことができます。

- PyxelアプリをHTMLファイルに変換する<br>
作成したアプリがPyxelアプリ形式（.pyxapp)になっている場合は、Pyxelのapp2htmlコマンドで単体で動作するHTMLファイルに変換することができます。

- Pyxelカスタム要素を使ってHTMLファイルを記述する<br>
Pyxel向けのカスタムタグを使用することで、既存のHTMLページへのアプリの組み込み等、細かいカスタマイズが可能です。

それぞれの使用方法について説明します。

## Pyxel Web Launcherを利用する

PythonコードのファイルやPyxelアプリ(.pyxapp)がGitHubに置いてある場合は、[Pyxel Web Launcher](https://kitao.github.io/pyxel/wasm/launcher/)で直接起動することができます。

Pyxel Web LauncherでPyxelアプリを起動する場合の書式は以下の通りです。

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=<githubのユーザー名>.<リポジトリ名>.<アプリのディレクトリ>.<拡張子を取ったアプリ名>
```

例えば、ユーザー名がtaro、リポジトリ名がtaro_repo、アプリのディレクトリがdist/games、アプリ名がshooter.pyxappだった場合は、

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.taro_repo.dist.games.shooter
```

がURLになります。

Launcher tool for the WebAssembly version of [Pyxel](https://github.com/kitao/pyxel), a retro game engine for Python.

If your Pyxel program is on GitHub, you can use this tool to run it directly in a web browser.

If you want to run a Pyxel program that is not on GitHub, please refer to [Pyxel Web Examples](https://kitao.github.io/pyxel/wasm/examples/index.html).

Usage
Run a Python script using Pyxel
https://kitao.github.io/pyxel/wasm/launcher/?run=user_name.repo_name.dir_name.script_without_extension

Add &packages=package1,package2,... to install [packages builtin in Pyodide](https://pyodide.org/en/stable/usage/packages-in-pyodide.html).

Add &gamepad=enabled to enable the virtual gamepad.

Play a Pyxel Application (.pyxapp)
https://kitao.github.io/pyxel/wasm/launcher/?play=user_name.repo_name.dir_name.pyxapp_without_extension

As well as running a Python script, packages and gamepad queries can be used.

Edit a Pyxel Resource File (.pyxres)
https://kitao.github.io/pyxel/wasm/launcher/?edit=user_name.repo_name.dir_name.pyxres_without_extension

Add &editor=image/tilemap/sound/music to change the starting editor.

## PyxelアプリからHTMLファイルに変換する

## Pyxelカスタム要素を使ってHTMLファイルを記述する

一方、Web版Pyxelでは、HTMLファイルに次の１行を追加するだけで準備完了です。

```html
<script src="https://cdn.jsdelivr.net/gh/kitao/pyxel/wasm/pyxel.js"></script>
```

# Pythonのコマンドを直接実行する

それでは実際にPythonでPyxelのプログラムを書いてみましょう。

Pythonコードを直接実行したい場合は、HTMLで`pyxel-run`タグの`script`属性に実行したいコードを記述します。例えばこんなファイルを作成して、

```html
<script src="https://cdn.jsdelivr.net/gh/kitao/pyxel/wasm/pyxel.js"></script>
<pyxel-run script="
import pyxel
pyxel.init(200, 150)
pyxel.cls(8)
pyxel.line(20, 20, 180, 130, 7)
pyxel.show()
"></pyxel-run>
```

それをpyxel.html等、適当なファイル名で保存してWebブラウザで開くと、次のような画面が表示されます。

[f:id:tkitao:20220925233248p:plain]

何の準備もなく、いきなりPython＋Pyxelのコードが実行できていることがお分かりいただけるでしょうか。

また、ファイルの形式は通常のHTMLですので、他のWebサービスと組み合わせることも可能です。

例えばオンラインWebプロトタイプ環境の[Code Pen](https://codepen.io/)でコードを入力すると、同様にPyxelを動作させることができます。

<p class="codepen" data-height="300" data-default-tab="html,result" data-slug-hash="XWqzgYe" data-user="kitao" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/kitao/pen/XWqzgYe">
  pyxel-run test</a> by Takashi Kitao (<a href="https://codepen.io/kitao">@kitao</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://cpwebassets.codepen.io/assets/embed/ei.js"></script>

Web (HTML/CSS/JavaScript)のためのサイトでPythonがいきなり動いているところが面白いですね。

# Pythonのファイルを実行する

HTMLファイルの中にPythonコードを書くのではなく、別ファイルを読み込んで実行したい場合は、`pyxel-run`タグの`root`属性と`name`属性を使います。

`root`はファイルを検索する起点となるディレクトリ、`name`はファイル名になります。ファイル名は起点からの相対パスで記述します。

例えば先ほどのPythonコードをpyxel.pyというファイル名で、HTMLファイルと同じディレクトリに置いた場合は、

```html
<script src="https://cdn.jsdelivr.net/gh/kitao/pyxel/wasm/pyxel.js"></script>
<pyxel-run root="." name="test.py"></pyxel-run>
```

のように書きます。なお、起点がカレントディレクトリ('.')である場合は、`root`属性は省略可能です。

ファイルの実行方法ですが、ローカルのHTMLファイルから別のローカルファイルを直接読み込むことは禁止されているため、実行のためのサーバーを立てることが必要になります。

Pythonが使える環境であれば、ファイルを置いたディレクトリで、

```python
python -m http.server
# MacやLinuxの場合はpythonの代わりにpython3を使ってください
```

と入力すれば現在ディレクトリを起点にサーバーが起動しますので、ブラウザから`http://localhost:8000/pyxel.html`のようにアクセスできます。

また、次のように起点となるディレクトリにURLを指定することもできます。

<p class="codepen" data-height="300" data-default-tab="html,result" data-slug-hash="LYmOLMg" data-user="kitao" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/kitao/pen/LYmOLMg">
  pyxel-triangle</a> by Takashi Kitao (<a href="https://codepen.io/kitao">@kitao</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://cpwebassets.codepen.io/assets/embed/ei.js"></script>

こちらの場合は読み込み先のファイルがローカルではないので、サーバーを立てなくてもブラウザで直接閲覧可能です。

# Pyxelアプリを実行する

同様にPyxelアプリ(.pyxapp)も`pyxel-play`タグで再生可能です。

<p class="codepen" data-height="300" data-default-tab="html,result" data-slug-hash="ExLbXzL" data-user="kitao" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/kitao/pen/ExLbXzL">
  pyxel-megaball</a> by Takashi Kitao (<a href="https://codepen.io/kitao">@kitao</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://cpwebassets.codepen.io/assets/embed/ei.js"></script>

# 他のパッケージを使用する

[Pyodideでサポートされているパッケージ](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)であれば、Web版Pyxelと一緒に使用することができます。

パッケージをインストールするには、`packages="package1,package2,..."`のようにカンマ区切りで`pyxel-run`や`pyxel-play`要素にパッケージ名を指定してください。

# バーチャルゲームパッドを使用する

`pyxel-run`、`pyxel-play`タグに次のように`gamepad="enabled"`を追加することで、タッチデバイスでバーチャルゲームパッドを使用することができます。

```html
 <pyxel-run name="02_jump_game.py" gamepad="enabled"></pyxel-run>
```

[f:id:tkitao:20221001185615p:plain:w250]

バーチャルゲームパッドは画面へのタッチ入力を、

- `GAMEPAD1_BUTTON_DPAD_UP`
- `GAMEPAD1_BUTTON_DPAD_DOWN`
- `GAMEPAD1_BUTTON_DPAD_LEFT`
- `GAMEPAD1_BUTTON_DPAD_RIGHT`
- `GAMEPAD1_BUTTON_A`
- `GAMEPAD1_BUTTON_B`
- `GAMEPAD1_BUTTON_X`
- `GAMEPAD1_BUTTON_Y`

の4つのゲームパッド用ボタンの入力に変換します。

