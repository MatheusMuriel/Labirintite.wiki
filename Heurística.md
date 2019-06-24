### Heurística Labirinto


## Objetos do jogo
O mapa do jogo é dividido em uma grade e cada elemento dessa grade tem um código. 

Começando pelo lado inferior esquerdo cada coluna é representada por uma _letra_ em ordem alfabética, e as linhas por um _numero_ em sequencia. Sendo assim A1, A2, B1, B2, ... ,ZZ99...

## Definição da heurística
A heurística do labirinto utiliza a [Distancia de Manhattan](https://pt.wikipedia.org/wiki/Geometria_pombalina) entre os pontos do estado atual e a saída do labirinto.

## Implementação dentro do jogo 
Cada objeto _estado_ pertencente ao espaço de estados tem um atributo _estado.heuristica_. 
Esse atributo é do tipo _HeuristicaLabirinto_, que esta no arquivo _heuristica.py_

Ex: 


![](https://i.imgur.com/Pxw8LHX.png)


Distancia Vertical = 2 


Distancia Horizontal = 2


heurística = Distancia Vertical + Distancia Horizontal = 4