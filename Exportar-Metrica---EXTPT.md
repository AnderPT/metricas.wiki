## Exportar Metricas

Este ponto de extensão consiste em fornecer em vários formatos a lista de métricas atual. 

Requesitos:

  * Implementar a classe ExportMetrix.java
  * Seguir as indicações no contrato da classe

Nesta extensão poderá aceder a uma interface do tipo de export, sendo que poderá escolher em HTML ou CSV. 
Depois de implementar a classe e arrancar com o componente, quando as métricas tiverem selecionadas e permir o botão de export metric, por defeito irá criar um ficheiro na sua pasta principal do computador (Home - para linux, NomeDoUtilizador - para windows).

Exemplo de utilização

> import pa.iscde.metrix.extensibility.ExportMetrix;
> import pa.iscde.metrix.extensibility.typeExport;

> public class TestExport implements ExportMetrix {

> 	public TestExport() {
> 		
> 	}

> 	@Override
> 	public typeExport exportMetrix() {
> 		
> 		return typeExport.CSV;
> 	}

> }

