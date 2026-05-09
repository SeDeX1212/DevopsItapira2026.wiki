# 4. Critérios de Inclusão e Exclusão

> **← [3. Bases e Strings de Busca](./3-Bases-e-Strings-de-Busca)** | **[5. Questões de Qualidade →](./5-Questoes-de-Qualidade)**

---

## Critérios de Inclusão

> O artigo PRECISA atender a **TODOS** estes critérios para ser incluído.

| Código | Critério | Pergunta para Verificar |
|:---|:---|:---|
| **CI-01** | Aborda BFS ou DFS como tema central ou secundário relevante | O algoritmo é o foco ou só aparece de passagem? |
| **CI-02** | Apresenta aplicação, comparação, implementação ou explicação didática | O artigo faz algo útil com o algoritmo? |
| **CI-03** | Publicado entre janeiro de 2020 e dezembro de 2025 | Está dentro do período de 5 anos? |
| **CI-04** | Idioma: português ou inglês | Consigo ler o artigo? |
| **CI-05** | Texto completo disponível (gratuito ou via instituição) | Tenho acesso ao artigo inteiro? |
| **CI-06** | Tipo: artigo de periódico, conferência, capítulo de livro, tese ou dissertação | Tem rigor acadêmico? |

---

## Critérios de Exclusão

> O artigo será **DESCARTADO** se atender a **PELO MENOS UM** destes critérios.

| Código | Critério | Pergunta para Verificar |
|:---|:---|:---|
| **CE-01** | Menciona BFS/DFS superficialmente (ex: apenas um parágrafo) | O artigo realmente discute o algoritmo? |
| **CE-02** | Foco exclusivo em A*, Dijkstra ou busca heurística sem relação com BFS/DFS | O tema central é outro algoritmo? |
| **CE-03** | Resumo expandido com menos de 3 páginas | Tem conteúdo suficiente? |
| **CE-04** | Artigo duplicado (manter versão mais completa) | Já existe outra versão? |
| **CE-05** | Sem metodologia clara ou puramente opinativo | O artigo tem método científico? |
| **CE-06** | Trabalho de conclusão de graduação | Tem profundidade acadêmica? |
| **CE-07** | Periódico predatório ou sem revisão por pares | A publicação é confiável? |

---

## Fluxograma de Seleção
Artigo encontrado
│
▼
┌─────────────────────────────┐
│ TESTE DE INCLUSÃO (6 checks)│
├─────────────────────────────┤
│ ✓ Aborda BFS/DFS? │──NÃO──┐
│ ✓ Faz algo útil? │──NÃO──┤
│ ✓ Período 2020-2025? │──NÃO──┤── DESCARTAR
│ ✓ Idioma acessível? │──NÃO──┤
│ ✓ Texto completo? │──NÃO──┤
│ ✓ Tipo acadêmico? │──NÃO──┘
└──────────┬──────────────────┘
│ SIM (todos)
▼
┌─────────────────────────────┐
│ TESTE DE EXCLUSÃO (7 checks)│
├─────────────────────────────┤
│ ✗ Superficial? │──SIM──┐
│ ✗ Foco em outro algoritmo? │──SIM──┤
│ ✗ Menos de 3 páginas? │──SIM──┤── DESCARTAR
│ ✗ Duplicado? │──SIM──┤
│ ✗ Sem metodologia? │──SIM──┤
│ ✗ TCC de graduação? │──SIM──┤
│ ✗ Periódico predatório? │──SIM──┘
└──────────┬──────────────────┘
│ NÃO (nenhum)
▼
┌────────┐
│ INCLUIR│
└────────┘