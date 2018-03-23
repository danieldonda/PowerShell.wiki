Funções são comandos em um script, que dura apenas durante a sessão em que estiver sendo executado. Quando terminar de usar os comandos em uma função ela não existirá mais na memória e isso é bem simples assim mesmo e fácil de implementar.


`Function Dia-Hora {`  
`write-host "Essa função fica na memoria durante a sessão ";`  
`Get-Date`  
`}`  
`Dia-Hora`  

Durante a sessão você pode chamar suas funções quantas vezes forem necessária, pois fica disponível como se fosse um comando. Nesse exemplo o comando é o Dia-Hora 

> O PowerShell ISE auto completa as suas funções

