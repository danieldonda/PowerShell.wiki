Um fator muito importante no uso de um programa ou linguagem de programação é ter uma base de conhecimento completa e atualizada.
Com o PowerShell temos um help atualizável e fácil de se usar.
> Marque essa página e quando estiver estudando o resto desse material e tiver dúvida sobre determinado comando ou sintaxe lembre-se que você pode pedir uma ajudinha ao Help do PowerShell.

Com acesso à Internet você pode atualizar a sua base de dados de ajuda. Lembre-se de executar o PowerShell como administrador.

`Update-Help`

Depois basta fazer o uso do help que pode ser bem simplificado com os cmdlets abaixo:

**Get-Help <cmdlet> **- Exibe o help no console
**Get-Help <cmdlet>** -Online -Exibe o help online na biblioteca do TechNet
Digamos que eu queira saber mais sobre **“ForEach-Object”**
`Get-Help ForEach-Object`
`Get-Help ForEach-Object -Online `– Acessa os recursos online
Get-Help ForEach-Object -Examples – Exibe exemplos do comando
Get-Help ForEach-Object -Detailed – Exibe um help datlhado
Get-Help ForEach-Object -ShowWindow - Exibe uma janela