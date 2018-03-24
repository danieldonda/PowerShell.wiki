A estrutura de um Script varia muito de acordo com o desenvolvedor do mesmo. 
A dica é manter simples, usar o recuo (indentação) de maneira consistente.

Mas quase sempre seguirá um padrão como:

**Comentários** que são extremamente importantes, tanto para você que criou o script como para aquele que irá executar.
Os comentários são iniciando com o símbolo # e quando você usa o PowerShell ISE eles ficam em verde.

`# Isso é um comentário importante sobre o scripts.`

É muito fácil comentar múltiplas linhas usando o <# #> :

`<# Aqui inicia um texto enorme....`  
`...`  
`...`  
`... e acaba depois de muitas linhas  #>_`  

Geralmente após os comentários vem as declarações, pois devem estar no início do script.

`$variavel = "Valor qualquer que ficará armazenado na variável"`

Em seguida o corpo do script onde existem os comandos e funções

### PowerShell/helloworld.ps1

`# Esse é um simples modelo de script com uma variável simples.`

`#Declarações`

`$variavel = "Hello World"`

`#Inicio do script`

`write-Output "Esse é o meu primeiro script e lá vai o famoso $variavel"`