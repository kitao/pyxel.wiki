# Pyxel Webの使用方法

Pyxel Webは、事前のインストール作業が必要なく、対応ブラウザ上であればスマートフォンやタブレットでも動作する、Web版のPyxelです。

Pyxel Webの利用方法には、次の3種類があります。

- **Pyxel Web LauncherにGitHubリポジトリを指定する**<br>
Pyxel Web LauncherページのURLにGitHubのリポジトリを指定すると、Webブラウザ上でアプリを動かすことができます。<BR>
アプリをGitHubで公開している場合は最も簡単な実行方法です。

- **PyxelアプリをHTMLファイルに変換する**<br>
アプリがPyxelアプリケーション形式 (.pyxapp) になっている場合は、Pyxelの`app2html`コマンドでHTMLファイルに変換できます。<BR>
作成したHTMLファイルはサーバーを必要とせず、単体で動作させることができます。

- **PyxelカスタムタグでHTMLファイルを記述する**<br>
Pyxel向けのカスタムタグを使用して、アプリを実行するHTMLファイルを記述します。<BR>
作成したHTMLファイルはサーバーでホスティングする必要がありますが、既存のHTMLページへの組み込み等、細かいカスタマイズが可能です。

それぞれの利用方法について説明します。

## Pyxel Web LauncherにGitHubリポジトリを指定する

PythonコードのファイルやPyxelアプリ (.pyxapp) がGitHub上で公開されている場合は、Pyxel Web Launcherで直接実行することができます。

Pyxel Web LauncherのURLの書式は以下の通りです。

```
https://kitao.github.io/pyxel/wasm/launcher/?<コマンド>=<githubのユーザー名>.<リポジトリ名>.<アプリのディレクトリ>.<拡張子を取ったファイル名>
```

コマンドには、Pythonスクリプトを実行する`run`、Pyxelアプリを実行する`play`、Pyxelエディターを起動する`edit`が指定できます。

例えば、ユーザー名がtaro、リポジトリ名がmy_repo、アプリのディレクトリがsrc/scenes、Pythonスクリプトファイルがtitle.pyの場合は、URLは次のようになります。

```
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.src.scenes.title
```

同様に、dist/gamesにあるshooter.pyxappを実行する場合のURLは次のようになります。

```
https://kitao.github.io/pyxel/wasm/launcher/?play=taro.my_repo.dist.games.shooter
```

また、`run`コマンドと`play`コマンドには、バーチャルゲームパッドを有効にする`gamepad`属性と、追加パッケージを指定する`packages`属性を指定することができます。

例えば、バーチャルゲームパッドを有効にして、追加パッケージとしてNumPyとPandasを使用する場合は、URLは次のようになります。

```
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.src.scenes.title&gamepad=enabled&packages=numpy,pandas
```

追加可能なパッケージは、[Pyodide対応済みパッケージ](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)のみになるので注意してください。

`edit`コマンドでは、`editor`属性でPyxelエディターの起動画面を指定することができます。

たとえば、`assets`ディレクトリにある`shooter.pyxres`ファイルを、Tilemapエディタ画面を起動画面にして編集する場合のURLは次のようになります。

```html
https://kitao.github.io/pyxel/wasm/launcher/?run=taro.my_repo.assets.shooter&editor=tilemap
```

## PyxelアプリをHTMLファイルに変換する

Pyxelアプリケーションファイル (.pyxapp) は以下のコマンドで単体動作するHTMLファイルに変換することができます。

```sh
pyxel app2html your_app.pyxapp
```

作成されたHTMLファイルはバーチャルゲームパッドがデフォルトで有効になっていますが、HTMLファイル内のカスタムタグを編集することで無効にすることも可能です。

## PyxelカスタムタグでHTMLファイルを記述する

HTMLファイルでPyxelのカスタムタグを記述するとPyxelアプリを実行することができます。

PyxelカスタムタグはHTMLに以下のスクリプトタグを追加すると使用できるようになります。

```html
<script src="https://cdn.jsdelivr.net/gh/kitao/pyxel/wasm/pyxel.js"></script>
```

Pythonコードを直接実行したい場合は、以下のように、HTMLで`pyxel-run`タグの`script`属性に実行したいコードを記述します。

```html
<pyxel-run script="
import pyxel
pyxel.init(200, 150)
pyxel.cls(8)
pyxel.line(20, 20, 180, 130, 7)
pyxel.show()
"></pyxel-run>
```

HTMLファイルの中に直接Pythonコードを書かずに、別ファイルを読み込んで実行したい場合は、`pyxel-run`タグに`root`属性と`name`属性を追加します。

`root`はファイルを検索する起点となるディレクトリ、`name`はファイル名になります。ファイル名は起点からの相対パスで記述します。

例えば先ほどのPythonコードをtest.pyというファイル名で、HTMLファイルと同じディレクトリに置いた場合は以下のように記述します。

```html
<pyxel-run root="." name="test.py"></pyxel-run>
```

なお、起点がカレントディレクトリ('.')である場合は、`root`属性は省略可能です。

ローカルのHTMLファイルから別のローカルファイルを直接読み込むことは禁止されているため、このファイルを実行するには、サーバーでのホスティングが必要になります。

Pythonが使える環境であれば、ファイルを置いたディレクトリで以下のコマンドを実行すると、簡易サーバーを起動することができます。

```python
python -m http.server
# MacやLinuxの場合はpythonの代わりにpython3を使ってください
```

サーバー起動後に、ブラウザから`http://localhost:8000/test.html`のようにアクセスできます。

同様にPyxelアプリ(.pyxapp)も`pyxel-play`タグで実行できます。

```html
<pyxel-play root="https://cdn.jsdelivr.net/gh/kitao/pyxel/python/pyxel/examples" name="megaball.pyxapp"></pyxel-play>
```

この例では`root`属性にファイルパスの代わりにURLを指定しています。

Pyxel Web Launcherと同様に、`pyxel-run`タグと`pyxel-play`タグには、バーチャルゲームパッドを有効にする`gamepad`属性と、追加パッケージを指定する`packages`属性を指定することができます。

例えば、バーチャルゲームパッドを有効にして、追加パッケージとしてNumPyとPandasを使用する場合は、URLは次のようになります。

```
<pyxel-run name="test.py" gamepad="enabled" packages="numpy,pandas"></pyxel-run>
```

追加可能なパッケージは[Pyodide対応済みパッケージ](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)のみになります。

`pyxel-edit`タグで、Pyxelエディターを起動することもできます。Pyxel Web Launcher同様に、`editor`タグで以下のように起動画面を指定することも可能です。

```html
<pyxel-edit root="assets" name="sample.pyxres" editor="image"></pyxel-edit>
```
