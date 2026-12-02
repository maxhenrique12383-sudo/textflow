TEXTFLOW
========

Editor de texto simples e rápido para Windows 10 e 11. Você escreve seus documentos com formatação, usa títulos, listas e links, ajusta o zoom e salva o resultado em um arquivo de texto.

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Escrever e nomear o documento
   - Área de escrita em formato de folha, com o aviso "Comece a digitar seu documento...".
   - Campo de título no topo (começa como "Documento sem título"). O nome digitado ali vira o nome do arquivo ao salvar.
   - Contador no rodapé que mostra a quantidade de palavras e de caracteres em tempo real.

2) Salvar
   - Botão "Salvar" no topo, menu Arquivo > Salvar ou atalho Ctrl+S.
   - O documento é salvo como arquivo .txt, com o nome que você colocou no título.
   - Depois de salvar, aparece o aviso "Salvo às HH:MM" no topo.

3) Novo documento
   - Menu Arquivo > Novo documento limpa a tela e volta o título para "Documento sem título".
   - Se já houver texto escrito, o programa pergunta se você quer descartar o documento atual.

4) Menus
   - Arquivo: Novo documento e Salvar.
   - Editar: Desfazer e Refazer.
   - Inserir: Linha horizontal e Link.
   - Visualizar: Zoom 75%, 100%, 125% e 150%.

5) Estilo do texto
   - Estilos de bloco: Parágrafo, Título 1, Título 2, Título 3 e Título 4.
   - Fontes: Georgia, Arial, Times New Roman, Courier New, Verdana e Inter.
   - Tamanhos de 8 a 48 (8, 9, 10, 11, 12, 14, 16, 18, 20, 24, 28, 32, 36 e 48), aplicados ao texto selecionado.
   - Negrito, itálico, sublinhado e tachado.
   - Os botões acendem sozinhos para mostrar a formatação do trecho onde o cursor está.

6) Alinhamento e listas
   - Alinhar à esquerda, centralizar, alinhar à direita e justificar.
   - Lista com marcadores.
   - Lista numerada.

7) Inserir link e linha horizontal
   - Link: abre uma janelinha para digitar o endereço. Se você esquecer o "https://", o programa coloca sozinho. O link abre em uma nova aba.
   - Linha horizontal: insere uma linha separadora no ponto onde o cursor está.

8) Zoom
   - Botões - e + ao lado do rótulo "Zoom", de 50% a 200%, de 10 em 10.
   - Também dá para escolher 75%, 100%, 125% ou 150% pelo menu Visualizar.

9) Desfazer e refazer
   - Botões na barra de ferramentas e no menu Editar.

10) Atalhos de teclado
   - Ctrl+B: negrito
   - Ctrl+I: itálico
   - Ctrl+U: sublinhado
   - Ctrl+Z: desfazer
   - Ctrl+Y: refazer
   - Ctrl+S: salvar


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do editor vem embutido no próprio programa.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, confortável para os olhos.


OBSERVAÇÕES IMPORTANTES
-----------------------

- O arquivo salvo é texto puro (.txt). Negrito, itálico, títulos, listas e links aparecem na tela do programa, mas não são gravados no arquivo.
- Nesta versão não existe a opção de abrir um arquivo já salvo.
- O documento não é salvo automaticamente. Salve antes de fechar o programa.
- A fonte Inter é carregada da internet. Sem conexão, o programa usa uma fonte padrão no lugar.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro
