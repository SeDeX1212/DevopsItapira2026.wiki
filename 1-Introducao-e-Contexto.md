# Introdução e Contexto

---

## O que são BFS e DFS?

BFS (Breadth-First Search) e DFS (Depth-First Search) são os dois algoritmos fundamentais para percorrer ou buscar em **grafos** e **árvores**. Eles são a base para sistemas de navegação, inteligência artificial, jogos, redes sociais e muito mais.

---

## Analogia: Explorar um Mapa

Imagine que você está em um labirinto e precisa explorá-lo totalmente. Existem duas estratégias:

### BFS (Busca em Largura)

Você explora **nível por nível**. Primeiro todos os corredores principais, depois os corredores que saem deles, e assim por diante.

> **Analogia visual:** Lente de uma câmera se abrindo — a área explorada se expande em ondas concêntricas a partir do ponto inicial.


### DFS (Busca em Profundidade)

Você escolhe um corredor e vai **até o fim** dele. Quando não pode mais avançar, volta ao último cruzamento e tenta outro caminho.

> **Analogia visual:** Trabalho de formigas — elas exploram tudo de um caminho antes de começar a se bifurcar.


<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-weight: inherit;"><span class="">Diferenças Essenciais</span></strong></h2><div class="ds-scroll-area ds-scroll-area--show-on-focus-within _1210dd7 c03cafe9" style="z-index: 0; --ds-scroll-area-gutters-disappear-delay: 1s; position: relative; overflow-x: auto; scrollbar-width: none; --padding-left: calc(( 1167px - (840px - 2*44px))/2 + (840px - 2*44px - 100%)); --padding-right: 54px; width: calc(100% + 153.5px); padding-left: calc(-100% + 959.5px); padding-right: 54px; margin-left: calc(100% - 959.5px); color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #3c3c3d; --scrollbar-hover: #545557; pointer-events: none; z-index: 1000; display: block; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; --container-height: 321px; position: sticky; top: 0px; left: 0px; right: 0px; width: 905.5px; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; display: block; top: 307px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -313px; width: 10px;"></div></div>
Aspecto | Path Tracing | BFS | DFS
-- | -- | -- | --
Domínio | Computação gráfica | Algoritmos de grafo | Algoritmos de grafo
Entrada | Cena 3D, luzes, materiais | Grafo + vértice inicial | Grafo + vértice inicial
Saída | Imagem 2D | Ordem de visita / caminho | Ordem de visita / caminho
Estratégia | Amostragem estocástica | Expansão nivelada | Exploração profunda
Estrutura de dados | Árvore de raios | Fila (Queue) | Pilha (Stack) ou recursão
Aleatoriedade | Sim (Monte Carlo) | Não | Não

</div><!--EndFragment-->
</body>
</html>