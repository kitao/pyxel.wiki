# Pyxel Webの使用方法

Pyxel Webは、事前のインストール作業が必要なく、対応ブラウザ上であれば、PCだけでなくスマートフォンやタブレットでも動作するWeb版のPyxelです。

Pyxel Webの利用方法には次の３種類があります。

- Pyxel Web LauncherにGitHubリポジトリを指定する<br>
Pyxel Web LauncherページのURLにGitHubのリポジトリを指定すると、Webブラウザ上でアプリを動かすことができます。<BR>
アプリをGitHubで公開している場合は最も簡単な実行方法です。

- PyxelアプリをHTMLファイルに変換する<br>
アプリがPyxelアプリケーション形式 (.pyxapp) になっている場合は、Pyxelの`app2html`コマンドでHTMLファイルに変換できます。<BR>
作成したHTMLファイルはサーバーを必要とせず、単体で動作させることができます。

- PyxelカスタムタグでHTMLファイルを記述する<br>
Pyxel向けのカスタムタグを使用して、アプリを実行するHTMLファイルを記述します。<BR>
作成したHTMLファイルはサーバーでホスティングする必要がありますが、既存のHTMLページへのアプリの組み込み等、細かいカスタマイズが可能です。

それぞれの利用方法について説明します。

## Pyxel Web LauncherにGitHubリポジトリを指定する

PythonコードのファイルやPyxelアプリ (.pyxapp) がGitHub上で公開されている場合は、Pyxel Web Launcherで直接実行することができます。

Pyxel Web LauncherのURLの書式は以下の通りです。

```html
https://kitao.github.io/pyxel/wasm/launcher/?<コマンド>=<githubのユーザー名>.<リポジトリ名>.<アプリのディレクトリ>.<拡張子を取ったファイル名>
```

コマンドには、Pythonスクリプトを実行する`run`、Pyxelアプリを実行する`play`、Pyxelエディターを起動する`edit`が指定できます。

例えば、ユーザー名がtaro、リポジトリ名がmy_repo、アプリのディレクトリがsrc/scenes、Pythonスクリプトファイルがアプリ名がtitle.pyの場合は、URLは次のようになります。

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.src.scenes.title
```

同様に、dist/gamesにあるshooter.pyxappを実行する場合のURLは次のようになります。

```html
https://kitao.github.io/pyxel/wasm/launcher/?play=taro.my_repo.dist.games.shooter
```

また、`run`コマンドと`play`コマンドには、バーチャルゲームパッドを有効にする`gamepad`属性と、追加パッケージのインストールを指定する`packages`属性を指定することができます。

たとえば、バーチャルゲームパッドを有効にして、追加パッケージとしてNumPyとPandasをインストールする場合は、URLは次のようになります。

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.src.scenes.title&gamepad=enabled&packages=numpy,pandas
```

追加可能なパッケージは、[Pyodide対応済みパッケージ](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)のみになります。

`edit`コマンドでは、`editor`属性で起動ページを指定することができます。

たとえば、`assets`ディレクトリにある`shooter.pyxres`ファイルをTilemapエディタ画面を起点に編集したい場合のURLは次のようになります。

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.assets.shooter&editor=tilemap
```

## PyxelアプリをHTMLファイルに変換する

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

