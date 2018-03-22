Os CMDLETS (pronunciado command-lets) é um comando. Uma pequena unidade de funcionalidade relacionada a um conjunto de recursos.
Você pode usar os CMDLETS da mesma maneira que usa um comando ou utilitário. Os **CMDLETS não são case sensitive**.
Os CMDLETS usam uma convenção simples de nomes, baseada em Verbo-Substantivo.
Por exemplo, o verto **get **que deve ser seguido de um substantivo, por exemplo, date. Na linha de comando podemos digitar então **get-date** e o resultado será apresentado na tela:

`Get-Date`

Os verbos do PS nem sempre são verbos em inglês, mas expressam ações específicas. Os substantivos são muito parecidos aos de qualquer idioma, uma vez que descrevem tipos específicos de objetos importantes na administração do sistema.
A seguir uma pequena lista de dos Verbos mais comuns usados no PowerShell:

| CMDLET (verbos) 	| Descrição                                                                                                                                                                                                                                             	|
|-----------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Add             	| Adiciona um recurso ou anexa um item em outro item.Adiciona um recurso ou anexa um item em outro item.Exemplo: Add-ComputerAssim como Adiciona um recurso ou anexa um item em outro item. Exemplo: Add-Computer Assim como tem o Add existe o Remove. 	|
| Clear           	| Remove um recurso.Exemplo:  Clear-Content                                                                                                                                                                                                             	|
| Close           	| Altera o estado de um recurso. Assim como existe Close existe o Open                                                                                                                                                                                  	|
| Format          	| Formata (arruma) objetos ou saídas em determinados layouts                                                                                                                                                                                            	|
| Get             	| Ação que recupera informações, por exemplo, uma lista de objetos Exemplo: Get-Command                                                                                                                                                                 	|
| Move            	| Move recursos de uma localização para outra                                                                                                                                                                                                           	|
| New             	| Cria um novo recurso de um item, como uma variável ou um evento.                                                                                                                                                                                      	|
| Show            	| Exibe informações relacionadas ao “substantivo                                                                                                                                                                                                        	|
| Start           	| Inicia uma instancia de um item como um serviço ou processo.                                                                                                                                                                                          	|
| Stop            	| Para uma instancia de um item como um serviço ou processo.                                                                                                                                                                                            	|

Esses são apenas alguns dos mais usados cmdlets e que certamente você usará com mais frequência que os demais.
Para ter uma lista completa dos cmdlets existentes use o comando:

`get-command -commandtype cmdlet`

## Show-Command
Na dúvida sobre como completar os parâmetros de determinado cmdlet, você pode carregar o painel de comandos mesmo no modo de linha de comando.O painel de comandos é uma janela gráfica muito similar ao painel de comandos do PowerShell ISE e permite a visualização dos parâmetros opcionais e obrigatórios dos cmdlets.
Para isso você pode usar o cmdlet Show-Command.

`Show-Command Get-Date`