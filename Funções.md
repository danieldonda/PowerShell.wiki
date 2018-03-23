O comando **Clear-Host** não é um cmdlet, porém possui o mesmo modelo de verbosubstantivo. O comando Clear-Host é na verdade uma função interna. 

Você executa uma função digitando seu nome exatamente da mesma forma que executa um cmdlet. Tanto os cmdlets quanto as funções podem receber parâmetros.

Um cmdlet é escrito em uma linguagem de programação .NET, normalmente C# é compilado , já uma função é escrita em **Powershell** (Ainda que você possa incluir códigos C#) e não é compilada. 

**Para listar as funções utilize o comando:**  
`get-command -commandtype function`

[Como criar funções](https://github.com/danieldonda/PowerShell/wiki/Criando-Fun%C3%A7%C3%B5es)