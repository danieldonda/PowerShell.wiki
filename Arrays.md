Array é uma matriz e permite armazenar informações em um índice.
Uma Array cria uma lista indexada de valores. Cada item é atribuído um número de índice exclusivo. Ao primeiro item em uma matriz é atribuído o valor de (0), o próximo item (1) e em (2), e assim por diante.

A criação de Array é feita com a criação de uma variável que armazena uma lista de dados separados por vírgula.

**`#Script que armazena uma lista de servidores em um Array e testa todos`**  
`$computadores = @("server1","server2","server3")`  
`$somacomputadores = $computadores.Count`  
`Write-Host "Esse script verifica se $somacomputadores srv estão online"`  
`$computadores `  
`Test-Connection $computadores -Count 1 `  

Neste exemplo cada computador na lista é armazenado como string e você pode recuperar os dados armazenados. Não esqueça que são atribuídos índices iniciando do 0.

**`#Script que armazena uma lista de servidores em um Array`**  
`$computadores = @("server1","server2","server3")  `  
`$computadores[0]  `  
`$computadores[1]  `  
`$computadores[2]  `  