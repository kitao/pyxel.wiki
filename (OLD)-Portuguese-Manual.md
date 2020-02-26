# <img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/assets/pyxel_logo_152x64.png">

**Pyxel** é uma engine de jogos retrô para Python.

Graças às suas especificações simples inspiradas em consoles de jogos retrô, assim como permitir a exibição de apenas 16 cores e apenas 4 sons poderem ser reproduzidos ao mesmo tempo, você pode se sentir à vontade para fazer jogos em estilo pixel art.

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

As especificações do console, APIs e paletas do Pyxel derivam dos incríveis [PICO-8](https://www.lexaloffle.com/pico-8.php) e [TIC-80](https://tic.computer/).

Pyxel é open source e livre para utilização. Vamos fazer jogos retrô com Pyxel!

## Especificações

- Executável no Windows, Mac e Linux
- Código escrito em Python3
- Paleta fixa de 16 cores
- 3 bancos de imagens de tamanho 256x256
- 8 tilemaps de tamanho 256x256
- 4 canais com 64 sons definíveis
- 8 músicas que podem combinar sons arbitrários
- Entrada de teclado, mouse e joystick
- Editor de imagem e som

### Paleta de cores

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/examples/screenshots/05_color_palette.png">

## Como instalar

### Windows

Após instalar o [Python3](https://www.python.org/), o seguinte comando `pip` instala o Pyxel:

```sh
pip install pyxel
```

### Mac

Após instalar o [Python3](https://www.python.org/) e [glfw](http://www.glfw.org/) (versão 3.2.1 ou superior), instale Pyxel com o comando `pip`.

Se o gerenciador de pacotes [Homebrew](https://brew.sh/) estiver instalado, o seguinte comando instala todos os pacotes necessários:

```sh
brew install python3 glfw
pip3 install pyxel
```

### Linux

Instale os pacotes necessários da maneira apropriada para cada distribuição. [glfw](http://www.glfw.org/) deve ser versão 3.2.1 ou superior.

**Ubuntu / Debian:**

```sh
sudo apt install python3 python3-pip libglfw3 libportaudio2
sudo pip3 install pyxel
```

**Fedora:**

```sh
sudo dnf install glfw portaudio
sudo pip3 install pyxel
```

### No caso da instalação falhar

Aparentemente há uma situação onde a instalação do Pyxel falha devido a influência do cache anterior do `pip`. Neste caso, tente executar o comando `pip` com a seguinte opção.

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

### Instalando exemplos

Após instalar o Pyxel, os exemplos serão copiados para o diretório atual com o seguinte comando:

```sh
install_pyxel_examples
```

Os exemplos podem ser executados como um programa Python comum:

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

## Como usar

### Criando uma aplicação Pyxel

Depois de importar o módulo Pyxel para o seu código Python, primeiro especifique o tamanho da janela com a função `init`, depois inicie a aplicação Pyxel com a função `run`.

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

Os argumentos da função `run` são as funções `update`, para atualizar cada frame, e `draw` para desenhar a tela quando for necessário. 

Em um programa de verdade, é recomendado botar código pyxel dentro uma classe, como feito abaixo:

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
        pyxel.rect(self.x, 0, self.x + 7, 7, 9)

App()
```

### Controles Especiais

Os seguintes controles especiais podem ser executados quando uma aplicação Pyxel estiver sendo executada.

- `Alt(Option)+1`  
Salva uma captura de tela para a área de trabalho
- `Alt(Option)+2`  
Reinicia o momento inicial do vídeo de captura de tela.
- `Alt(Option)+3`  
Salva um vídeo de captura de tela (gif) para a área de trabalho (até 30 segundos)
- `Alt(Option)+0`  
Ativa/desativa o monitor de performance (fps, update time, e draw time)
- `Alt(Option)+Enter`  
Ativa/desativa tela cheia

### Pyxel Editor

O Pyxel Editor pode criar imagens e sons utilizados em uma aplicação Pyxel.

Pyxel Editor é inicializado com o seguinte comando:

```sh
pyxeleditor [pyxel_resource_file]
```

Se o arquivo Pyxel resource (.pyxel) especificado existir, o arquivo é carregado, se não existir, um novo arquivo é criado com o nome especificado. Se o arquivo resource for omitido, o nome será `my_resource.pyxel`.

Depois de inicializar o Pyxel Editor, o arquivo pode ser trocado ao clicar e arrastar outro arquivo.

O arquivo resource criado pode ser carregado com a função `load`.

Pyxel Editor tem os seguintes modos de edição.

**Editor de Imagem:**

O modo para editar bancos de imagem.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/image_editor.gif">

Ao clicar e arrastar outro arquivo png na tela do Image Editor, a imagem pode ser carregada no banco de imagens atualmente selecionado.

**Editor de Tilemap:**

O modo para editar tilemaps em que imagens dos bancos de imagens são organizados em um padrão de tiles.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/tilemap_editor.gif">

**Editor de Som:**

O modo para editar sons.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/sound_editor.gif">

**Editor de Musica:**

O modo para editar músicas nas quais os sons são organizados na ordem de execução.

<img src="https://raw.githubusercontent.com/kitao/pyxel/master/pyxel/editor/screenshots/music_editor.gif">

### Outros métodos de criação de resources

Imagens Pyxel e tilemaps também podem ser criadas da seguinte forma:

- Criar uma imagem a partir de uma lista de strings com a função `Image.set` ou `Tilemap.set`
- Carregar um arquivo png na paleta do Pyxel com a função `Image.load`

Como Pyxel usa a mesma paleta que [PICO-8](https://www.lexaloffle.com/pico-8.php), ao criar imagens para Pyxel, é recomendado utilizar o [Aseprite](https://www.aseprite.org/) com a paleta PICO-8.

Sons Pyxel também podem ser criados da seguinte maneira:

- Criar um som a partir de strings com a função `Sound.set` ou `Music.set`

Favor consultar a referência da API para o uso dessas funções.

## Referência da API

### Sistema

- `width`, `height`  
A largura e a altura da tela.

- `frame_count`  
O número dos quadros decorridos

- `init(width, height, [caption], [scale], [palette], [fps], [border_width], [border_color])`  
Inicializa a aplicação Pyxel com o tamanho de tela (`width`, `height`). A largura e a altura máxima da tela é 255  
Também é possível especificar o título da janela com `caption`, a ampliação do display com `scale`, a paleta de cores com `palette`, a taxa de quadros com `fps` e a largura e cor da margem de fora da tela com `border_width `e` border_color`. `palette` é especificada como uma lista de 16 elementos de cor de 24 bits, ` border_color` como cor de 24 bits

- `run(update, draw)`  
Inicia a aplicação Pyxel e chama a função `update` para atualização de quadros e a função `draw` para desenhar

- `run_with_profiler(update, draw)`  
Inicia a aplicação Pyxel com um profiler e chama a função `update` para atualização de quadros e a função `draw` para desenhar. Exibe o tempo de processamento de cada função quando a aplicação é encerrada 

- `quit()`  
Encerra a aplicação Pyxel no fim do quadro atual

### Resource
- `save(filename)`  
Salva o arquivo resource (.pyxel) no diretório do script de execução

- `load(filename)`  
Lê o arquivo resource (.pyxel) do diretório do script de execução

### Entrada
- `mouse_x`, `mouse_y`  
A posição atual do cursor do mouse

- `btn(key)`  
Retorna `True` se `key` é pressionada, caso contrário retorna `False` ([lista de definições de teclas](https://github.com/kitao/pyxel/blob/master/pyxel/constants.py))

- `btnp(key, [hold], [period])`  
Retorna `True` se `key` for pressionada naquele quadro, caso contrário retorna`False`. Quando `hold` e `period` são especificados, `True` será retornado durante o intervalo de quadros `period`, enquanto `key` estiver pressionada por mais que `hold` quadros

- `btnr(key)`  
Retorna `True` se `key` for solta naquele quadro, caso contrário retorna `False`

- `mouse(visible)`  
Se `visible` for `True`, mostra o cursor do mouse. Se for `False`, esconde. Mesmo se o cursor do mouse não for vísivel, sua posição é atualizada.

### Gráficos

- `image(img, [system])`  
Opera o banco de imagens `img`(0-2) (veja a classe de Imagem). Se `system` for` True`, o banco de imagens 3 do sistema pode ser acessado  
e.g. `pyxel.image(0).load(0, 0, 'title.png')`

- `tilemap(tm)`<br>
Opera o tilemap `tm`(0-7) (ver a classe de Tilemap)

- `clip(x1, y1, x2, y2)`  
Define a área de desenho da tela para (`x1`, `y1`)-(`x2`, `y2`). Reseta a área de desenho com `clip()`

- `pal(col1, col2)`  
Substitui a cor `col1` com `col2` ao desenhar. Use `pal()` para resetar para a paleta inicial

- `cls(col)`  
Limpar a tela com a cor `col`

- `pix(x, y, col)`  
Desenha um pixel de cor `col` em (`x`, `y`)

- `line(x1, y1, x2, y2, col)`  
Desenha uma linha da cor `col` de (`x1`, `y1`) até (`x2`, `y2`)

- `rect(x1, y1, x2, y2, col)`  
Desenha um retângulo da cor `col` de (`x1`, `y1`) até (`x2`, `y2`)

- `rectb(x1, y1, x2, y2, col)`  
Desenha o contorno de um retângulo da cor `col` de (`x1`, `y1`) até (`x2`, `y2`)

- `circ(x, y, r, col)`  
Desenha um círculo de raio `r` e cor `col` em (`x`, `y`)

- `circb(x, y, r, col)`  
Desenha o contorno de um círculo de raio `r` e cor `col` em (`x`, `y`)

- `blt(x, y, img, sx, sy, w, h, [colkey])`    
Copia a região de tamanho (`w`, `h`) de (`sx`, `sy`) do banco de imagens `img`(0-2) para (`x`, `y`). Se um valor negativo for definido para `w` e/ou `h`, será invertido horizontalmente e/ou verticalmente. Se `colkey` for especificada, será tratado como cor transparente.

- `bltm(x, y, tm, u, v, w, h, [colkey])`  
Desenha o tilemap `tm`(0-7) em (`x`, `y`) de acordo com a informação de tile de tamanho (`w`, `h`) da posição (`u`, `v`). Se `colkey` for especificada, será tratada como cor transparente. Um tile do tilemap é desenhado com tamanho 8x8, e se o número do tile for 0, indica a região (0, 0)-(7, 7) do banco de imagens, se for 1, indica (8, 0)-(15, 0)

- `text(x, y, s, col)`  
Desenha uma string `s` de cor `col` em (`x`, `y`)

### Audio

- `sound(snd)`  
Opera o som `snd`(0-63) (ver a classe de Som). Se `system` é `True`, o som 64 para o sistema, pode ser acessado
e.g. `pyxel.sound(0).speed = 60`

- `music(msc)`  
Opera a música msc (0-7) (ver a classe de Musica)

- `play(ch, snd, loop=False)`  
Reproduz o banco de som `snd`(0-63) no canal `ch`(0-3). Tocar em ordem quando `snd` for uma lista

- `playm(msc, loop=False)`
Reproduz a música msc (0-7)

- `stop([ch])`
Interrompe a reprodução de todos os canais. Se `ch` (0-3) for especificado, somente este será interrompido

### Classe de Imagem

- `width`, `height`  
Largura e altura da imagem

- `data`  
Os dados da imagem (array NumPy)

- `get(x, y)`    
Pega os dados da imagem em (`x`, `y`)  

- `set(x, y, data)`  
Define a imagem como uma lista de strings em (`x`, `y`)  
e.g. `pyxel.image(0).set(10, 10, ['1234', '5678', '9abc', 'defg'])`

- `load(x, y, filename, [dirname])`  
Lê a imagem png do diretório do script de execução ou o `dirname` em (`x`, `y`)

- `copy(x, y, img, sx, sy, width, height)`  
Copia a região do tamanho (`width`, `height`) da posição (`sx`, `sy`) do banco de imagens `img`(0-2) para (`x`, `y`)

### Classe de Tilemap

- `width`, `height`  
A largura e a altura do tilemap

- `data`  
Os dados do tilemap (array Numpy)

- `refimg`  
O banco de imagens referenciado pelo tilemap

- `get(x, y)`  
Pega os dados do tilemap em (`x`, `y`)

- `set(x, y, data, [refimg])`
Define os dados do tilemap em (`x`, `y`) com um valor ou uma lista de strings. Se `refimg` for especificada, o banco de dados referenciado pelo tilemap também é definido    
e.g. `pyxel.tilemap(0).set(0, 0, ['000102', '202122', 'a0a1a2', 'b0b1b2'], 1)`

- `copy(x, y, tm, u, v, w, h)`  
Copia a região de tamanho (`w`, `h`) da posição (`u`, `v`) da tilemap `tm`(0-7) para (`x`, `y`)

### Classe de Som

- `note`  
Lista de notas (0-127) (33 = 'A2' = 440Hz)

- `tone`  
Lista de tons (0:Triangle / 1:Square / 2:Pulse / 3:Noise)

- `volume`  
List de volume (0-7)

- `effect`
Lista de efeitos (0:None / 1:Slide / 2:Vibrato / 3:FadeOut)

- `speed`  
Duração de uma nota (120 = 1 segundo por tom)

- `set(note, tone, volume, effect, speed)`  
Define uma nota, tom, volume e efeito com uma string. Se a duração do tom, volume e duração do efeito forem mais curtas que a nota, será repetido do começo

- `set_note(note)`  
Define a nota com uma string consistindo de 'CDEFGAB'+'#-'+'0123' ou 'R'. Não diferencia maiúsculas e minúsculas e espaços são ignorados  
e.g. `pyxel.sound(0).set_note('G2B-2D3R RF3F3F3')`

- `set_tone(tone)`  
Define um tom com uma string consistindo de 'TSPN'. Não diferencia maiúsculas e minúsculas e espaços são ignorados  
e.g. `pyxel.sound(0).set_tone('TTSS PPPN')`

- `set_volume(volume)`  
Define o volume com uma string consistindo de '01234567'. Não diferencia maiúsculas e minúsculas e espaços são ignorados  
e.g. `pyxel.sound(0).set_volume('7777 7531')`

- `set_effect(effect)`  
Define o efeito com uma string consistindo de 'NSVF'. Não diferencia maiúsculas e minúsculas e espaços são ignorados  
e.g. `pyxel.sound(0).set_effect('NFNF NVVS')`

### Classe de Musica

- `ch0`  
Lista de sound (0-63) a tocar no canal 0

- `ch1`  
Lista de sound (0-63) a tocar no canal 1

- `ch2`  
Lista de sound (0-63) a tocar no canal 2

- `ch3`  
Lista de sound (0-63) a tocar no canal 3

- `set(ch0, ch1, ch2, ch3)`  
Define a lista de sound(0-63) de todos os canais  
e.g. `pyxel.music(0).set([0, 1], [2, 3], [4], [])`

- `set_ch0(data)`  
Define a lista de sound(0-63) do canal 0

- `set_ch1(data)`  
Define a lista de sound(0-63) do canal 1

- `set_ch2(data)`  
Define a lista de sound(0-63) do canal 2

- `set_ch3(data)`  
Define a lista de sound(0-63) do canal 3

## Como contribuir

### Reportando um problema

Use o [issue tracker](https://github.com/kitao/pyxel/issues) para reportar bugs e enviar pedidos feature/aprimoramento.
Antes de enviar, procure no issue tracker para ter certeza de que não há algo similar em aberto.

Quando for enviar, selecione o template apropriado [neste link](https://github.com/kitao/pyxel/issues/new/choose).

### Testes manuais

Qualquer pessoa é bem vinda a testar manualmente o código e reportar bugs ou enviar sugestões de aprimoramento no issue tracker!

### Enviando um pull request

Patches/correções serão aceitas na forma de pull requests (PRs). Tenha certeza de que o que o pull request tenta resolver esteja em aberto no issue tracker.

Será considerado que todo pull request tenha concordado a ser publicado sob a [licença MIT](https://github.com/kitao/pyxel/blob/master/LICENSE).

## Outras informações

- [Wiki](https://github.com/kitao/pyxel/wiki)
- [Subreddit](https://www.reddit.com/r/pyxel/)

## Licença

Pyxel está sob [MIT license](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT). Pode ser reutilizado dentro de um software proprietário desde que todas as cópias do software licenciado incluam uma cópia dos termos da licença MIT e o aviso dos direitos autorais.