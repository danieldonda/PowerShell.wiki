Dependendo das configurações do seu servidor, você terá determinados módulos disponíveis.
Se você instalar Roles e Features aumenta o seu arsenal de cmdlets relacionado aos módulos existentes.
Nas versões anteriores do PowerShell, no Windows Server 2008 R2 por exemplo, você não poderia fazer a instalação de um recurso sem antes carregar o modulo ServerManager.

## Listando módulos

Para listar os módulos do seu servidor ou estação execute o cmdlets:

`Get-Module –ListAvailable`

E você verá que existem diversos módulos interessantes e alguns deles vamos utilizar ao longo desse material.
Se você listou os módulos disponíveis em seu sistema e que agora começar a fazer uso de algum deles, você deve usar o comando.

`Get-Command –Module NomeDoModulo`

Exemplo

`Get-Command –Module NetTCPIP`

E uma lista dos cmdlets específicos para esse modulo será listada. Isso é extremamente importante, pois temos muitos e muitos cmdlets para cada modulo. 

## Importando módulos
A importação de módulos no PowerShell é simples e rápida.

`Import-Modulo NomeDoModulo`