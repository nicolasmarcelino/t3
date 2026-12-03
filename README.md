# T3
Repositório do T3 registrando o problema, os marcos e a solução.

# Problema F
[Codeforces 449B Jzzhu and Cities (caminho mínimo)](https://codeforces.com/problemset/problem/449/B)

_Resumo: dado um país com cidades conectadas por estradas e rotas de trem saindo da capital, deseja-se fechar o máximo de rotas de trem sem alterar a distância mínima da capital até qualquer cidade. Uma rota de trem só precisa ser mantida se ela for indispensável para atingir essa distância mínima, ou seja, se for mais curta que qualquer caminho por estradas, ou se for igual a ele e não houver outro caminho (por estrada) de mesmo comprimento. Para cada cidade, no máximo uma rota de trem precisa ser mantida._

# Participantes
_Grupo D:_
- Nicolas Marcelino da Mota
- Gabriel Rocha da Cunha

# Modelagem

O problema foi modelado como um grafo ponderado e não direcionado, em que as cidades são os vértices e as estradas e rotas de trem são as arestas, cada uma com seu comprimento como peso. Algoritmicamente, o grafo é representado por uma lista de adjacência: cada posição corresponde a um vértice e armazena a lista de arestas incidentes a ele.

Como o problema pede para decidir quais rotas de trem podem ser fechadas, é necessário diferenciá-las das estradas. Por isso, cada aresta possui um atributo que indica o seu tipo (`road` ou `train`).

# Complexidade

A solução tem custo **O((V + E) log V)**, em que V é o número de cidades e E é o número total de ligações (estradas mais rotas de trem, já que os trens também são arestas do grafo).

| Etapa | Custo |
|---|---|
| Dijkstra | O((V + E) log V) |
| Empate (dentro do `relax`) | O(1) por aresta |
| Contagem dos trens | O(V) |
| **Total** | **O((V + E) log V)** |

# Referências
A solução foi desenvolvida a partir das adaptações do código Java de apoio de *Algorithms* (SEDGEWICK; WAYNE, 4. ed.), disponibilizadas pelo Prof. Ricardo Carubbi no repositório [RPG](https://github.com/carubbi/RPG/).
