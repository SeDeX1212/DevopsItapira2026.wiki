# Lacunas de Pesquisa

> **← [5. Questões de Qualidade](./5-Questoes-de-Qualidade)** | **[7. Resultados Obtidos →](./7-Resultados-Obtidos)**

---

## Principais Lacunas Identificadas

Com base na revisão da literatura, estas são as oportunidades de pesquisa ainda não exploradas:

---

### L-01: Poucos artigos em português com abordagem didática aprofundada

> **Problema Central:** Falta material didático em português  
> **Oportunidade:** Criar conteúdo nacional de qualidade

**Descrição:** Falta material acadêmico de qualidade em português que explique BFS e DFS de forma realmente didática, com exemplos contextualizados e linguagem acessível.

| O que falta | Por que importa |
|:---|:---|
| Livros e artigos nacionais com exemplos brasileiros | Estudantes dependem de material em inglês |
| Padronização da terminologia em português | Confusão entre "largura" e "amplitude" |
| Materiais adaptados à cultura local | Maior engajamento e compreensão |

---

### L-02: Escassez de estudos com visualizações interativas validadas

> **Problema Central:** Ferramentas visuais não validadas  
> **Oportunidade:** Testar o que realmente funciona no ensino

**Descrição:** Existem ferramentas visuais para ensinar BFS e DFS, mas quase ninguém testou formalmente se elas realmente funcionam melhor que métodos tradicionais.

| O que falta | Por que importa |
|:---|:---|
| Experimentos com grupo de controle | Saber se a ferramenta realmente ensina melhor |
| Comparação entre tipos de visualização | Descobrir qual abordagem é mais efetiva |
| Estudos de retenção de longo prazo | Verificar se o aprendizado se mantém |

---

### L-03: Falta de análise de BFS/DFS em grafos dinâmicos

> **Problema Central:** Grafos mudam, algoritmos não acompanham  
> **Oportunidade:** Adaptar BFS/DFS para tempo real

**Descrição:** Quase todos os estudos assumem que o grafo não muda, mas no mundo real (redes sociais, trânsito, jogos online) tudo muda o tempo todo — e ninguém estudou isso a fundo.

| Aplicação | Tipo de Mudança | Desafio |
|:---|:---|:---|
| Redes de transporte | Rotas bloqueadas, trânsito | Recalcular sem reiniciar |
| Redes sociais | Novos usuários e conexões | Atualizar caminhos incrementalmente |
| Jogos multiplayer | Jogadores se movem | Pathfinding em tempo real |
| IoT | Dispositivos entram/saem | Topologia variável |

---

### L-04: Estudos limitados com hardware moderno (GPU, paralela)

> **Problema Central:** Comparação apenas em CPU antiga  
> **Oportunidade:** Explorar GPU e computação paralela

**Descrição:** Todo mundo compara BFS e DFS em CPU tradicional, mas ninguém testou seriamente como eles se comportam em GPUs e arquiteturas paralelas modernas — onde o BFS pode brilhar e o DFS enfrenta desafios.

| O que comparar | Hardware |
|:---|:---|
| BFS sequencial vs paralelo | CPU multi-core, GPU |
| BFS vs DFS em GPU | NVIDIA, AMD |
| Estruturas de dados para GPU | Bitset, fila lock-free |
| Consumo energético | Medição de watts/operação |

---

## Resumo das Lacunas

| Lacuna | Dimensão | Complexidade | Impacto Potencial |
|:---|:---|:---|:---|
| **L-01** | Idioma/Educação | Média | Alto no Brasil |
| **L-02** | Educação/Tech | Alta | Alto global |
| **L-03** | Algoritmos/Tech | Alta | Alto em jogos/IoT |
| **L-04** | Performance/Tech | Alta | Alto em HPC |

---

> **Próximo →** [7. Resultados Obtidos](./7-Resultados-Obtidos)