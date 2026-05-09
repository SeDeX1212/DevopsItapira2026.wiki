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


## Diferenças Essenciais

| Aspecto | Path Tracing | BFS | DFS |
|---------|--------------|-----|-----|
| **Domínio** | Computação gráfica | Algoritmos de grafo | Algoritmos de grafo |
| **Entrada** | Cena 3D, luzes, materiais | Grafo + vértice inicial | Grafo + vértice inicial |
| **Saída** | Imagem 2D | Ordem de visita / caminho | Ordem de visita / caminho |
| **Estratégia** | Amostragem estocástica | Expansão nivelada | Exploração profunda |
| **Estrutura de dados** | Árvore de raios | Fila (Queue) | Pilha (Stack) ou recursão |
| **Aleatoriedade** | Sim (Monte Carlo) | Não | Não |