## Adcionar uma nova métrica

Neste ponto de extensão poderá a qualquer momento adicionar uma nova métrica com um Nome à escolha mas com condições limitadas do cálculo da mesma.

Para extender com sucesso este ponto de extesnão deverá seguir os primeiros paços no Wiki.
Quando colocar o componente nas Extensões poderá clicar no botão do lado direito em cima da extensão e escolher qual o tipo de extensão pretendida onde tem:

* newMetric - Extensão onde poderá adicionar o nome da métrica, e calculas o seu valor com a lista de métricas existentes.

* newPredefinedMetric - Extensão onde poderá adicionar o nome como atributo do schema, escolher o tipo de métrica dos tipos disponibilizados do "Browse", e de seguida implementar o método onde escolherá as métricas que pretende fazer o calculo.

* newMetricVisit - Extensão onde poderá adicionar o nome da métrica e calcular o seu valor utilizado uma classe que extenda o ASTVisitor. 


#### New Predefined Metric 
Condições:
  * Escolher uma ou mais métricas num conjunto limitado de métricas por defeito (métricas simples) 
  * Escolher o tipo de operação que pretende fazer com as métricas escolhidas

Requesitos:
  * Implementar a classe NewMetric.java
  * Seguir as indicações no contrato da classe

Nesta extensão poderá invocar uma classe de enumerados que contêm as métricas básicas dos quais é possível fazer operações com os valores. 

Um exemplo de uma nova métrica a ser aplicada é por exemplo a métrica "Número de métodos sem construtor", que consiste em contar os números dos métodos retirando o número de construtores, sendo que o tipo de calculo de métrica aplicado neste exemplo deverá ser o "SUBTRACT", e duas métricas o "NUMBER_OF_METHODS" e "NUMBER_OF_CONSTRUCTORS" nesta mesma ordem colocadas no ArrayList de retorno.

