## Adcionar uma nova métrica

Neste ponto de extensão poderá a qualquer momento adicionar uma nova métrica com um Nome à escolha mas com condições limitadas do cálculo da mesma.

Condições:
  * Escolher uma ou mais métricas num conjunto limitado de métricas por defeito (métricas simples) 
  * Escolher o tipo de operação que pretende fazer com as métricas escolhidas

Requesitos:
  * Implementar a classe NewMetric.java
  * Seguir as indicações no contrato da classe

Nesta extensão poderá invocar duas classes de enumerados que contêm o tipo de cálculo das métricas, e outra com as métricas básicas dos quais é possível fazer operações com os valores. 

Um exemplo de uma nova métrica a ser aplicada é por exemplo a métrica "Número de métodos sem construtor", que consiste em contar os números dos métodos retirando o número de construtores, sendo que o tipo de calculo de métrica aplicado neste exemplo deverá ser o "SUBTRACT", e duas métricas o "NUMBER_OF_METHODS" e "NUMBER_OF_CONSTRUCTORS" nesta mesma ordem colocadas no ArrayList de retorno.

