# 3. Bases e Strings de Busca

> **← [2. Termos e Sinônimos](./2-Termos-e-Sinonimos)** | **[4. Critérios de Inclusão e Exclusão →](./4-Criterios-de-Inclusao-e-Exclusao)**

---

## Bases de Dados Utilizadas

| Base | URL | Área | Justificativa |
|:---|:---|:---|:---|
| **Google Acadêmico** | [scholar.google.com](https://scholar.google.com/) | Multidisciplinar | Ampla cobertura, artigos em português e inglês |
| **IEEE Xplore** | [ieeexplore.ieee.org](https://ieeexplore.ieee.org/) | Computação/Engenharia | Artigos de alta qualidade em algoritmos |
| **ACM Digital Library** | [dl.acm.org](https://dl.acm.org/) | Computação | Principal base para ciência da computação |

---

## Strings de Busca

### String 1: Abrangente (Português + Inglês)

("busca em largura" OR "busca em profundidade" OR BFS OR DFS)
AND
("grafos" OR "árvores" OR "estrutura de dados")
AND
("comparação" OR "desempenho" OR "aplicação" OR "ensino" OR "explicação")



**Versão em Inglês:**

("breadth-first search" OR "depth-first search" OR BFS OR DFS)
AND
("graphs" OR "trees" OR "data structures")
AND
("comparison" OR "performance" OR "application" OR "teaching" OR "explanation")

#### Resultados

| Base | Resultados | Tempo |
|:---|:---|:---|
| Google Acadêmico | 4.260 | 0,14s |
| ACM | 11.728 | - |
| IEEE | 1.897 | - |

---

### String 2: Restritiva (Alta Precisão)

**Versão para Google Academico:**
intitle:"breadth-first search" AND intitle:"depth-first search" "comparison" "graph" "complexity" filetype:pdf

**Versão para IEEE:**
("Document Title":"breadth-first search" OR "Document Title":"depth-first search")
AND ("Abstract":"comparison" OR "Abstract":"comparative" OR "Abstract":"performance")
AND ("Full Text & Metadata":"graph" OR "Full Text & Metadata":"tree")
AND ("Full Text & Metadata":"complexity" OR "Full Text & Metadata":"algorithm")

**Versão para ACM:**
Title:("breadth-first search" OR "depth-first search")
AND Abstract:("comparison" OR "comparative" OR "performance")
AND Fulltext:("graph" OR "tree")
AND Fulltext:("complexity" OR "algorithm")

| Base | Resultados | Tempo |
|:---|:---|:---|
| Google Acadêmico | 2 | 0,07s |
| ACM | 31 | - |
| IEEE | 67 | - |

---

## Artigo de Exemplo Encontrado

| Título | Base | Data |
|:---|:---|:---|
| [Formigas em Grafo](https://sol.sbc.org.br/index.php/ercemapi/article/view/17908/17742) | Google Acadêmico | 14/09/2021 |

---

> **Próximo →** [4. Critérios de Inclusão e Exclusão](./4-Criterios-de-Inclusao-e-Exclusao)