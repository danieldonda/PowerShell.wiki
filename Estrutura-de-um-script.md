A estrutura de um Script varia muito de acordo com o desenvolvedor do mesmo.
Mas quase sempre seguirá um padrão como:

Comentários que são extremamente importantes, tanto para você que criou o script como para aquele que irá executar.
Os comentários são iniciando com o símbolo # e quando você usa o PowerShell ISE eles ficam em verde.

`# Isso é um comentário importante sobre o scripts.`

Geralmente após os comentários vem as declarações, pois devem estar no início do script.

`$variavel = "Valor qualquer que ficará armazenado na variável"`

## WScript.Shell

A classe WScript.Shell é f para qualquer utilizador de escrita do Windows VBScript scripts de gerenciamento. Ele contém uma coleção de métodos úteis para a criação de scripts no Windows.

`$wshell = New-Object -com WScript.Shell`
`$wshell | Get-Member`