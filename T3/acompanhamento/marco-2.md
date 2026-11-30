# Marco 2 — Escolha do algoritmo

## Algoritmo escolhido

**Ford-Fulkerson com busca em largura (Edmonds-Karp)**.

### Justificativa

- O problema pede um **corte mínimo**, e o Ford-Fulkerson calcula o fluxo máximo e, ao terminar, também entrega o corte mínimo.
- A última busca, que não alcança `t`, deixa marcados exatamente os vértices do lado de `s`. As ruas com uma ponta marcada e outra não marcada formam a resposta.
- A **BFS** escolhe sempre um caminho aumentante com o menor número de arcos, o que garante um limite de tempo que não depende dos valores das capacidades. É a estratégia usada em `algs4-java/algs4/FordFulkerson.java`, do repositório da disciplina.
- Os **arcos residuais** permitem desfazer uma escolha anterior. Em redes de fluxo em geral, sem eles uma escolha ruim de caminho poderia terminar com um fluxo menor que o máximo. O Marco 3 mostra um arco residual sendo usado.

| Algoritmo | Por que não resolve este problema |
|---|---|
| Kruskal / Prim | Constroem uma árvore que conecta os vértices com menor custo. |
| Dijkstra | Encontra caminhos mínimos, não o menor conjunto de arestas que separa `s` de `t`. |

## Representação da instância pequena

Utilizamos o exemplo do enunciado, com `V = 4` e `E = 5`:

```text
4 5
1 2
1 3
2 3
3 4
1 4
```

```text
(s) 1 ------- 2
    | \       |
    |   \     |
    |     \   |
(t) 4 ------- 3
```

Cada rua gera dois arcos de capacidade 1 (10 arcos). Na `algs4`, cada arco é guardado na lista (`Bag`) dos seus dois extremos: em um para avançar e no outro para o sentido residual. A `Bag` insere no início, portanto a ordem de leitura é **a inversa da inserção**.

| Vértice | `adj[v]` (ordem de percurso) |
|---|---|
| `1` | `4→1, 1→4, 3→1, 1→3, 2→1, 1→2` |
| `2` | `3→2, 2→3, 2→1, 1→2` |
| `3` | `4→3, 3→4, 3→2, 2→3, 3→1, 1→3` |
| `4` | `4→1, 1→4, 4→3, 3→4` |

## Validação da entrada

| Verificação | Instância | Resultado |
|---|---|---|
| `2 ≤ n ≤ 500` | `n = 4` | válido |
| `1 ≤ m ≤ 1000` | `m = 5` | válido |
| há exatamente `m` ruas | 5 linhas | válido |
| `1 ≤ a, b ≤ n` | valores entre 1 e 4 | válido |
| no máximo uma rua por par | 5 pares distintos | válido |

O `main` de `src/Main.java` verifica os quatro primeiros itens. O último é garantido pelo enunciado.

## Saída esperada

```text
2
3 4
1 4
```

Por que o valor é `2`:

- **não dá para ser mais que 2:** o vértice `4` tem apenas duas ruas (`3—4` e `1—4`); fechando ambas, ele fica isolado;
- **não dá para ser menos que 2:** existem dois caminhos sem ruas em comum, `1—4` e `1—3—4`; fechar uma única rua não interrompe os dois.

A saída é validada quando: `k` é mínimo, são impressas exatamente `k` ruas da entrada e, sem elas, não há caminho de `1` até `n`. Como várias respostas podem ser aceitas, não basta comparar o texto.

## Complexidade de pior caso

Sejam `V` o número de vértices, `E` o número de ruas e `F` o valor do fluxo máximo. A rede tem `2E` arcos.

### Tempo

| Etapa | Custo |
|---|---|
| Construir a rede | `O(V + E)` |
| Verificar o fluxo inicial (`isFeasible`, uma vez) | `O(V + E)` |
| Uma BFS (cada arco aparece em duas listas, no máximo `4E` análises) | `O(V + E)` |
| Aumentar o fluxo por um caminho (no máximo `V − 1` arcos) | `O(V)` |
| Extrair o corte | `O(E)` |

Quantidade de buscas:

- **Edmonds-Karp em geral:** com `A` arcos, há no máximo `V·A/2` caminhos aumentantes e o tempo é proporcional a `V·A²` no pior caso (material da disciplina, para redes conexas). Aqui `A = 2E`, portanto `O(V·E²)`.
- **Neste problema:** todas as capacidades são 1, então cada aumento soma 1 ao fluxo. Além disso, `F ≤ min(grau(1), grau(n)) ≤ V − 1`. São no máximo `F + 1` buscas.

```text
Tempo = O((F + 1) · (V + E))  ⊆  O(V · (V + E))
```

Nos limites do problema: até `500` buscas, cada uma com cerca de `500 + 4000` operações básicas, ou seja, aproximadamente `2,25 milhões` no limite superior.

### Espaço

| Estrutura | Custo |
|---|---|
| Rede (`2E` objetos `FlowEdge` e `4E` nós nas `Bag`) | `O(V + E)` |
| `marked`, `edgeTo` e `Queue` | `O(V)` |
| Vetor de ruas e texto de saída | `O(E)` |

```text
Espaço total    = O(V + E)
Espaço auxiliar da BFS = O(V)
```