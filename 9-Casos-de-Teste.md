# Casos de Teste - Simulador de Pathfinding BFS e DFS

## Informações do Sistema

| Campo | Valor |
|---------|---------|
| Sistema | Simulador de Pathfinding |
| Versão | v1.0 |
| Plataforma | Unity |
| Algoritmos | BFS (Breadth-First Search) e DFS (Depth-First Search) |
| Objetivo | Encontrar um caminho entre o ponto inicial e o destino em um mapa utilizando algoritmos de busca |

---

# CT-001 - Validação do Algoritmo BFS

## Informações Gerais

| Campo | Valor |
|---------|---------|
| Código do Teste | CT-001 |
| Nome do Teste | Validar Busca em Largura (BFS) |
| Responsável | Acyr |
| Data do Teste | 29/05/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Tela Principal |
| Tipo de Teste | Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|---------|---------|
| Objetivo do Teste | Verificar se o algoritmo BFS encontra o menor caminho disponível entre origem e destino |
| Explicação da Tela | Tela contendo um mapa em grade, seleção de destino e botão BFS |
| Pré-condições | Sistema carregado e mapa disponível para navegação |
| Dados de Entrada | Seleção de um ponto de destino válido no mapa |
| Passos para Execução | 1. Abrir o sistema.<br>2. Selecionar um destino.<br>3. Clicar no botão **BFS**.<br>4. Aguardar a execução da busca. |
| Resultado Esperado | O algoritmo deve explorar os nós por níveis e retornar o menor caminho possível até o destino |
| Resultado Obtido | O algoritmo percorreu os nós vizinhos em camadas sucessivas e encontrou o caminho mínimo |
| Status | Aprovado |
| Evidências | Captura de tela da execução do BFS |
| Observações | O algoritmo visitou um maior número de nós antes de encontrar o destino, porém garantiu a menor rota |

![alt](https://github.com/user-attachments/assets/5be14b84-9d71-44d9-9fac-bafecc2bcdca)

### Resultado do Teste

| Critério Avaliado | Resultado |
|------------------|------------|
| Encontrou destino | Sim |
| Encontrou menor caminho | Sim |
| Funcionamento visual correto | Sim |
| Travamentos | Não |

---

# CT-002 - Validação do Algoritmo DFS

## Informações Gerais

| Campo | Valor |
|---------|---------|
| Código do Teste | CT-002 |
| Nome do Teste | Validar Busca em Profundidade (DFS) |
| Responsável | Acyr |
| Data do Teste | 29/05/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Tela Principal |
| Tipo de Teste | Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|---------|---------|
| Objetivo do Teste | Verificar se o algoritmo DFS encontra um caminho válido entre origem e destino |
| Explicação da Tela | Tela contendo um mapa em grade, seleção de destino e botão DFS |
| Pré-condições | Sistema carregado e mapa disponível para navegação |
| Dados de Entrada | Seleção de um ponto de destino válido no mapa |
| Passos para Execução | 1. Abrir o sistema.<br>2. Selecionar um destino.<br>3. Clicar no botão **DFS**.<br>4. Aguardar a execução da busca. |
| Resultado Esperado | O algoritmo deve explorar profundamente um caminho antes de retornar e testar alternativas |
| Resultado Obtido | O algoritmo percorreu um ramo completo até encontrar o destino, realizando retrocesso quando necessário |
| Status | Aprovado |
| Evidências | Captura de tela da execução do DFS |
| Observações | O algoritmo encontrou uma rota válida, porém não necessariamente a mais curta |

![alt](https://github.com/user-attachments/assets/c1efac42-51b7-4432-ba97-1bf0769498f0)

### Resultado do Teste

| Critério Avaliado | Resultado |
|------------------|------------|
| Encontrou destino | Sim |
| Encontrou menor caminho | Não garantido |
| Funcionamento visual correto | Sim |
| Travamentos | Não |

---

# Comparação dos Resultados

| Código | Algoritmo | Encontrou Destino | Menor Caminho | Status |
|----------|------------|------------------|---------------|---------|
| CT-001 | BFS | Sim | Sim | Aprovado |
| CT-002 | DFS | Sim | Não Garantido | Aprovado |

---

# Conclusão

- **BFS (Breadth-First Search)** apresentou melhor desempenho para encontrar o menor caminho possível.
- **DFS (Depth-First Search)** encontrou rotas válidas com menor necessidade de armazenamento de nós, porém sem garantia de optimalidade.
- Nenhum erro funcional ou travamento foi identificado durante a execução dos testes.