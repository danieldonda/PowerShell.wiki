Antes do PowerShell o mais rápido comando para verificar o IP da máquina era o **IPconfig **e o **IPConfig /All**. Esse comando ainda é útil e rápido e pode ser completado com o TAB, mas não os seus parâmetros.
E como adicionar um endereço IP ? Usando o comando **Netsh **que ainda permite tal tarefa ou é claro com o PowerShell.
Podemos gerenciar vários recursos de rede usando os cmdlets relacionados que você pode listar com o comando:

`Get-Command *NetIP* e Get-Command *NetAdap*`  
E como verbo teremos as variações 
* Get
* Remove
* Set
* Enable, Disable
* E outros….

Aqui vamos listar os cmdlets mais simples e comuns que podem fazer parte da sua rotina de gerenciamento de servidores.
**Get-NetIPAddress** – Exibe informações a respeito do endereçamento IP, importante para verificar qual o index na placa do IP que você está buscando.  
**Get-NetAdapter** - Exibe informações a respeito dos seus adaptadores de rede.

## Listando as placas de redes
`Get-NetAdapter`  

Você pode filtrar o resultado com parâmetros.
`Get-NetAdapter -Name Ethernet`  

## Alterando o endereço IP da placa de rede

`Get-NetIPAddress`  
`New-NetIPAddress –InterfaceIndex 12 –IPAddress 192.168.0.1`  

Neste outro exemplo está sendo definido o endereço IP a máscara em forma de prefixo e o gateway:
`New-NetIPAddress –InterfaceIndex 12 –IPAddress 192.168.0.1 -PrefixLength 24 -`  
`DefaultGateway 192.168.0.5`  

Para remover:  
`Remove-NetIPAddress –IPAddress 192.168.0.1 -DefaultGateway 192.168.0.5`  

## Habilitando o DHCP na Interface

`Set-NetIPInterface –InterfaceIndex 12 –Dhcp Enabled`  
`Set-NetIPInterface –InterfaceIndex 12 –Dhcp Disabled`  

## Adicionando um DNS

`Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses`  
`192.168.0.1`  

## Renomeando a placa de rede.
`Rename-NetAdapter -Name Ethernet -NewName "Rede Ethernet"41`  

## Habilitando e Desabilitando uma Placa de rede
`Disable-NetAdapter -name Ethernet`  
`Enable-NetAdapter -name Ethernet`  

# NIC Teaming
NIC Teaming é um recurso implementado no do Windows Server 2012 que pode ser usado para separar o tráfego que utiliza VLANs e com 2 até 32 placas de rede você pode fazer um balanceamento de rede e failover . Você pode listar os cmdlets para gerenciar NIC Teaming com o comando:

`Get-Command *NetLBFO*`  

## Criando um NIC Team
`New-NetLbfoTeam -Name NICTeam1 -TeamMembers Ethernet1, Ethernet2`  


