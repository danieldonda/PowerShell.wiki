Alias são como apelidos para os cmdlets e funções:
Por exemplo, podemos usar o comando `clear-host `para limpar a tela, porém existe o alias chamado `clear` que executa o `clear-host`.

**Liste todos os Alias com o seguinte comando:**
`get-command -commandtype alias`

m bom exemplo de Alias é para listagem de diretórios e você pode usar qualquer um dos Alias abaixo:
* LS – UNIX
* DIR – MS-DOS
* Get-ChildItem – PowerShell

## Criando um Alias

`Set-Alias Dia Get-Date`

O comando acima irá criar um alias chamado Dia para o cmdlet Get-Date.