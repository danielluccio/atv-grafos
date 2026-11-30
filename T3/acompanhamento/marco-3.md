# Marco 3 — Rastreamento manual

## Estruturas de dados (algs4 Java)

| Estrutura | Classe | Finalidade | Estado inicial |
|---|---|---|---|
| Rede | `FlowNetwork` | `adj[v]` é uma `Bag` com os arcos ligados a `v` | 10 arcos |
| Arco | `FlowEdge` | guarda `v`, `w`, `capacity` e `flow` | `capacity = 1`, `flow = 0` |
| `marked` | `boolean[]` | vértices alcançados na BFS atual | todos `false` |
| `edgeTo` | `FlowEdge[]` | arco usado para descobrir cada vértice | todos `null` |
| `queue` | `Queue<Integer>` | fila FIFO da BFS | vazia; depois recebe `s = 1` |
| `value` | `double` | valor do fluxo | `0.0` |

`marked`, `edgeTo` e `queue` são recriados a cada BFS. Os fluxos dos arcos e `value` são mantidos.

## Capacidade residual

Para um arco `v → w`:

```text
residual em direção a w = capacity - flow   (avançar)
residual em direção a v = flow              (desfazer)
```

A BFS só atravessa um arco se o residual for maior que zero e o outro extremo ainda não estiver marcado.

## Instância

```text
(s) 1 ------- 2
    | \       |
    |   \     |
    |     \   |
(t) 4 ------- 3
```

Os vizinhos são analisados na ordem das `Bag` apresentadas no Marco 2. Nas tabelas, são omitidos os arcos ignorados que não influenciam a decisão.

## BFS 1

| Passo | Retirado | Arco analisado | Decisão | `queue` |
|---|---|---|---|---|
| 0 | — | — | marcar `1` | `[1]` |
| 1 | `1` | `1→4` (res 1) | marcar `4`, `edgeTo[4] = 1→4` | `[4]` |
| 2 | | `1→3` (res 1) | marcar `3`, `edgeTo[3] = 1→3` | `[4, 3]` |
| 3 | | `1→2` (res 1) | marcar `2`, `edgeTo[2] = 1→2` | `[4, 3, 2]` |

`t = 4` foi marcado, então a busca para após terminar a lista do vértice `1`.

- `marked`: `[1:T; 2:T; 3:T; 4:T]`
- `edgeTo`: `2: 1->2 0/1`; `3: 1->3 0/1`; `4: 1->4 0/1`
- Caminho (voltando por `edgeTo`): `4 ← 1`, ou seja, **`1 → 4`**
- Gargalo: `1`
- Atualização: `flow(1→4) = 1`
- **`value = 1`**

## BFS 2

| Passo | Retirado | Arco analisado | Decisão | `queue` |
|---|---|---|---|---|
| 0 | — | — | reiniciar; marcar `1` | `[1]` |
| 1 | `1` | `1→4` (res 0) | ignorar: arco saturado | `[]` |
| 2 | | `1→3` (res 1) | marcar `3`, `edgeTo[3] = 1→3` | `[3]` |
| 3 | | `1→2` (res 1) | marcar `2`, `edgeTo[2] = 1→2` | `[3, 2]` |
| 4 | `3` | `3→4` (res 1) | marcar `4`, `edgeTo[4] = 3→4` | `[2, 4]` |

- `marked`: `[1:T; 2:T; 3:T; 4:T]`
- `edgeTo`: `2: 1->2 0/1`; `3: 1->3 0/1`; `4: 3->4 0/1`
- Caminho: `4 ← 3 ← 1`, ou seja, **`1 → 3 → 4`**
- Gargalo: `min(1, 1) = 1`
- Atualização: `flow(1→3) = 1` e `flow(3→4) = 1`
- **`value = 2`**

## BFS 3

| Passo | Retirado | Arco analisado | Decisão | `queue` |
|---|---|---|---|---|
| 0 | — | — | reiniciar; marcar `1` | `[1]` |
| 1 | `1` | `1→4` e `1→3` (res 0) | ignorar: saturados | `[]` |
| 2 | | `1→2` (res 1) | marcar `2`, `edgeTo[2] = 1→2` | `[2]` |
| 3 | `2` | `2→3` (res 1) | marcar `3`, `edgeTo[3] = 2→3` | `[3]` |
| 4 | `3` | `3→4` (res 0) | ignorar: saturado | `[]` |
| 5 | | `4→3` (res 0 em direção a `4`) | ignorar: não há fluxo para desfazer | `[]` |

A fila esvaziou sem marcar `4`. Não existe outro caminho aumentante e o algoritmo termina.

## Evolução dos fluxos

Notação `fluxo/capacidade`; em negrito, o arco alterado naquele aumento.

| Arco | Início | Após BFS 1 | Após BFS 2 | Final |
|---|---:|---:|---:|---:|
| `1->2` | 0/1 | 0/1 | 0/1 | 0/1 |
| `2->1` | 0/1 | 0/1 | 0/1 | 0/1 |
| `1->3` | 0/1 | 0/1 | **1/1** | 1/1 |
| `3->1` | 0/1 | 0/1 | 0/1 | 0/1 |
| `2->3` | 0/1 | 0/1 | 0/1 | 0/1 |
| `3->2` | 0/1 | 0/1 | 0/1 | 0/1 |
| `3->4` | 0/1 | 0/1 | **1/1** | 1/1 |
| `4->3` | 0/1 | 0/1 | 0/1 | 0/1 |
| `1->4` | 0/1 | **1/1** | 1/1 | 1/1 |
| `4->1` | 0/1 | 0/1 | 0/1 | 0/1 |
| `value` | 0 | 1 | 2 | **2** |

Conservação: no vértice `3` entra 1 (`1→3`) e sai 1 (`3→4`). Saem 2 unidades de `1` e chegam 2 em `4`.

## Corte mínimo e resultado

Estado de `marked` na última BFS:

| Vértice | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| `marked` | true | true | true | false |
| `edgeTo` | `null` | `1→2` | `2→3` | `null` |

```text
S = {1, 2, 3}        T = {4}
```

| Rua | Lados | Faz parte do corte? |
|---|---|---|
| `1—2` | S, S | não |
| `1—3` | S, S | não |
| `2—3` | S, S | não |
| `3—4` | S, T | **sim** |
| `1—4` | S, T | **sim** |

```text
2
3 4
1 4
```

**Justificativa:** o corte tem capacidade `2`, igual ao valor do fluxo. Nenhum fluxo pode ser maior que a capacidade de um corte, então o fluxo é máximo e o corte é mínimo.

---

## Complemento: uso do arco residual

A instância do enunciado não precisa desfazer fluxo. A instância abaixo (`V = 6`, `E = 7`, arquivo `dados/entrada-aresta-reversa.txt`) mostra esse caso. A ordem das linhas da entrada importa, pois define a ordem das `Bag`.

```text
6 7
1 4
1 2
4 3
2 5
3 2
3 6
5 6
```

```text
(s) 1 ----- 2 ----- 5
    |       |       |
    4 ----- 3 ----- 6 (t)
```

| BFS | Evolução da `queue` | Caminho aumentante | `value` |
|---|---|---|---:|
| 1 | `[1]` → `[2, 4]` → `[4, 3, 5]` → `[3, 5]` → `[5, 6]` | `1 → 2 → 3 → 6` | 1 |
| 2 | `[1]` → `[4]` → `[3]` → `[2]` → `[5]` → `[6]` | `1 → 4 → 3 ⇢ 2 → 5 → 6` | 2 |
| 3 | `[1]` → `[]` | não existe | 2 |

Na BFS 2, o trecho `3 ⇢ 2` percorre o arco `2→3` **ao contrário**. O residual em direção a `2` é `flow = 1`, e o aumento faz `flow(2→3)` voltar a `0`. **Observação:** como cada rua tem dois arcos, o arco `3→2` também tinha residual 1 e levaria ao mesmo vértice. A BFS usa o `2→3` reverso porque ele aparece primeiro em `adj[3]`. Nas duas opções, o fluxo líquido na rua `2—3` fica zero.

Os dois caminhos finais são:

```text
1 → 2 → 5 → 6
1 → 4 → 3 → 6
```

| Ao final da | Arcos com fluxo `1/1` (os demais, `0/1`) | `marked` verdadeiros |
|---|---|---|
| BFS 1 | `1→2`, `2→3`, `3→6` | 1 a 6 |
| BFS 2 | `1→2`, `1→4`, `2→5`, `3→6`, `4→3`, `5→6` | 1 a 6 |
| BFS 3 | sem alteração | apenas 1 |

Na BFS 3, apenas `1` é marcado. Logo `S = {1}` e a saída é:

```text
2
1 4
1 2
```

---

## Explicação individual de uma etapa no código

Código em `src/Main.java`. A divisão abaixo é uma **proposta**; cada integrante deve confirmar sua etapa e saber explicá-la com as próprias palavras.

| Integrante | Etapa | Trecho |
|---|---|---|
| Daniel Lucio de Castro | Busca do caminho aumentante | `FordFulkerson.hasAugmentingPath` |
| Juan Doth Camerino Costa Coelho | Gargalo e atualização do fluxo | construtor de `FordFulkerson`, `residualCapacityTo`, `addResidualFlowTo` |
| Guilherme Machado Faria | Construção da rede e corte mínimo | `Main.main`, `FlowNetwork.addEdge`, `inCut` |

### Etapa A — `hasAugmentingPath`

```java
while (!queue.isEmpty() && !marked[t]) {
    int v = queue.dequeue();

    for (FlowEdge e : G.adj(v)) {
        int w = e.other(v);

        // if residual capacity from v to w
        if (e.residualCapacityTo(w) > 0) {
            if (!marked[w]) {
                edgeTo[w] = e;
                marked[w] = true;
                queue.enqueue(w);
            }
        }
    }
}
return marked[t];
```

É uma BFS como a de `BreadthFirstPaths`, com duas diferenças: só atravessa arcos com capacidade residual e para quando `t` é marcado. `edgeTo` guarda o **arco**, e não o vértice anterior, porque depois é preciso alterar o fluxo desse arco.

### Etapa B — gargalo e aumento

```java
double bottle = Double.POSITIVE_INFINITY;
for (int v = t; v != s; v = edgeTo[v].other(v)) {
    bottle = Math.min(bottle, edgeTo[v].residualCapacityTo(v));
}

for (int v = t; v != s; v = edgeTo[v].other(v)) {
    edgeTo[v].addResidualFlowTo(v, bottle);
}

value += bottle;
```

O primeiro laço volta de `t` até `s` procurando a menor capacidade residual. O segundo percorre o mesmo caminho aplicando esse valor: soma no sentido do arco e subtrai no sentido contrário. Neste problema o gargalo é sempre `1`.

### Etapa C — rede e corte

```java
G.addEdge(new FlowEdge(a, b, 1));
G.addEdge(new FlowEdge(b, a, 1));
...
if (maxflow.inCut(s[0]) != maxflow.inCut(s[1])) {
    out.append(s[0]).append(' ').append(s[1]).append('\n');
    k++;
}
```

Cada rua vira dois arcos porque pode ser usada nos dois sentidos. O corte percorre as ruas **originais** e seleciona as que têm um extremo em `S` e outro em `T`, evitando imprimir a mesma rua duas vezes.