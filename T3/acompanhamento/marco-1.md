# Marco 1 — Formulação

## Problema

O problema atribuído à equipe no T3 é o **CSES 1695 — Police Chase**: https://cses.fi/problemset/task/1695

Um assaltante saiu do banco (cruzamento `1`) e quer chegar ao porto (cruzamento `n`) pelas ruas da cidade. A polícia quer impedir a fuga fechando ruas. Precisamos descobrir o **menor número de ruas** que, fechadas, deixam o porto inalcançável a partir do banco, e dizer **quais** são essas ruas.

## Entrada, saída, objetivo e restrições

**Entrada:** a primeira linha contém `n` (cruzamentos) e `m` (ruas). Cada uma das `m` linhas seguintes contém `a b`, indicando uma rua de mão dupla entre os cruzamentos `a` e `b`.

**Saída:** um inteiro `k`, a quantidade mínima de ruas a fechar, seguido de `k` linhas com essas ruas. Qualquer solução mínima é aceita.

**Objetivo:** separar o cruzamento `1` do cruzamento `n` removendo o menor número possível de arestas.

**Restrições:**

- `2 ≤ n ≤ 500`
- `1 ≤ m ≤ 1000`
- `1 ≤ a, b ≤ n`
- existe no máximo uma rua entre dois cruzamentos
- limite de tempo: 1,00 s; limite de memória: 512 MB

## Modelagem

- **Vértices:** os cruzamentos, numerados de `1` a `n`.
- **Origem `s`:** vértice `1` (banco).
- **Destino `t`:** vértice `n` (porto).
- **Arestas:** as ruas.
- **Direção:** o grafo do problema é **não direcionado**. Na rede de fluxo, cada rua `a — b` vira dois arcos: `a → b` e `b → a`.
- **Capacidades:** cada arco tem **capacidade 1**, pois fechar qualquer rua custa o mesmo (uma rua).
- **Pesos:** não há distâncias nem custos nas ruas.

## Família do problema

**Fluxo em redes**, na forma de **corte mínimo** entre `s` e `t`.

Um conjunto de ruas cuja remoção separa `1` de `n` é um corte `s–t`. Com capacidade 1 em cada rua, a capacidade do corte é a própria quantidade de ruas fechadas. Pelo teorema **fluxo máximo = corte mínimo**:

```text
menor número de ruas fechadas = valor do fluxo máximo de 1 até n
```

Não é um problema de árvore geradora mínima (não queremos conectar todos os vértices com menor custo) nem de caminho mínimo (não queremos um trajeto, e sim bloquear todos os trajetos).