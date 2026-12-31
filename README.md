# Projeto Cordel

Fiz esta página em setembro de 2022, estudando HTML e CSS pelo Curso em Vídeo, para apresentar o poema "Cordel Moderno", de Milton Duarte. Era um dos desafios do curso — ele também está guardado como `d012` no meu repositório `html-css` — e foi um dos primeiros projetos em que senti que a página tinha cara de página de verdade, e não só de exercício.

Montei tudo em uma página só: um cabeçalho, as estrofes em seções alternadas e o rodapé. Nas seções com imagem de fundo, usei `background-attachment: fixed` para criar aquele efeito parallax em que o texto desliza por cima da foto enquanto a gente rola a página. Para a tipografia, trabalhei com tamanhos em unidades de viewport (`vw` e `vh`), assim as letras acompanham o tamanho da tela, e escolhi duas fontes do Google Fonts que combinam com o clima do cordel: Passion One nos títulos e Sriracha nos versos. Deixei as fontes declaradas como variáveis CSS em `estilo/style.css`, um hábito que comecei a criar ali e uso até hoje. O texto original do poema ficou guardado em `cordel-moderno.txt`.

Para ver, é só abrir o `index.html` no navegador. É HTML e CSS puros, sem nada para instalar — só as fontes precisam de internet para carregar.
