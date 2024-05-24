
![image](https://github.com/ramoncodeiro/Atividade465Anos/assets/160085973/a41c5ac4-8a40-4279-95bc-a112b221fe42)

Nessa primeira tela, utilizamos a cor azul para remeter ao mar e diretamente aos portos da região litorânea de São Paulo, que é o tema da aplicação. Percebe-se imediatamente a possibilidade de pesquisar durante o repositório do aplicativo, podendo-se também, usar os filtros caso precise-se de uma pesquisa avançada. 

![image](https://github.com/ramoncodeiro/Atividade465Anos/assets/160085973/e38163a6-75c9-4b81-b747-d7ba9f9e8017)

Há um carrossel com imagens dos principais portos logo abaixo. Além disso, os cinco botões em lista levam a diferentes partes da plataforma. No canto inferior esquerdo está um pop-up, que abre para uma seleção dos portos por sua localização.

![image](https://github.com/ramoncodeiro/Atividade465Anos/assets/160085973/af87a44f-a32b-4943-9657-361c0af58228)

Scaffold:
Motivo do Uso: O Scaffold é um widget básico para a estrutura de layout da tela. Ele fornece suporte para a barra de aplicativos, rodapés flutuantes (floating action buttons), e uma área de corpo para o conteúdo principal.
Funcionalidades: Cria uma estrutura básica para a tela, permitindo a adição de elementos como AppBar e body.

AppBar:
Motivo do Uso: A AppBar é utilizada para criar a barra superior da aplicação, que pode conter títulos, ícones de navegação e ações.
Funcionalidades: Exibe o título da aplicação e ações como botões de pesquisa.

Container:
Motivo do Uso: O Container é um widget flexível usado para decorar seus filhos com preenchimento, margens, bordas e cores.
Funcionalidades: Usado para definir a cor de fundo azul que remete ao mar.

TextField:
Motivo do Uso: O TextField é utilizado para criar um campo de entrada de texto, permitindo ao usuário pesquisar no repositório do aplicativo.
Funcionalidades: Permite a entrada e edição de texto pelo usuário.

IconButton:
Motivo do Uso: O IconButton é usado para ações que envolvem ícones, como a ativação da pesquisa avançada.
Funcionalidades: Exibe ícones interativos que podem realizar ações quando pressionados.

CarouselSlider (teria que fazer o uso de um pacote externo):
Motivo do Uso: Para criar um carrossel de imagens interativas dos principais portos.
Funcionalidades: Permite a rotação de imagens de maneira suave e interativa.

ListView:
Motivo do Uso: O ListView é ideal para exibir uma lista de itens rolável, como os cinco botões que levam a diferentes partes da plataforma.
Funcionalidades: Exibe uma lista de itens que podem ser rolados verticalmente.

ListTile:
Motivo do Uso: O ListTile é usado para criar itens de lista padrão com título, subtítulo e ícones.
Funcionalidades: Exibe os botões em formato de lista com ícones e textos.

Positioned:
Motivo do Uso: O Positioned é usado dentro de um Stack para posicionar o pop-up no canto inferior esquerdo.
Funcionalidades: Define a posição exata de um widget dentro de um Stack.

PopupMenuButton:
Motivo do Uso: O PopupMenuButton é usado para criar um menu pop-up que abre uma seleção de portos por localização.
Funcionalidades: Exibe um menu pop-up ao ser pressionado, contendo opções de seleção

