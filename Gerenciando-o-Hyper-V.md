O gerenciamento do Hyper-V através do PowerShell é bem rico e não é possível enumerar todos os cmdlets e funções que podemos faz uso aqui nesse e-book. Mas você encontrar uma lista completa dos cmdlets em http://technet.microsoft.com/enus/library/hh848559(v=wps.620).aspx

Mesmo assim, vamos enumerar alguns cmdlets que podem ser uteis e também nos orientar no gerenciamento do Hyper-V.

**Criar uma máquina virtual chamada “Máquina Virtual 1” com 512MB**  
`New-VM -Name "Virtual Machine 1" -MemoryStartupBytes 512MB`  

**Criar um novo disco virtual dinâmico VHDx com 10 GB na pasta c:\VHD**  
`New-VHD –Path c:\vhd\Base.vhdx –SizeBytes 10GB`  

**Adicionar VHDx para uma máquina virtual**  
`Add-VMHardDiskDrive -VMName "Virtual Machine 1" -Path c:\vhd\Base.vhdx`  

**Criar um SNAPSHOT**  
`Checkpoint-VM -Name "Virtual Machine 1" -SnapshotName AntesdoServicePack`  
`Get-VMSnapshot –VMName "Virtual Machine 1"`  

**Ligar e Desligar uma VM**  
`Start-VM –Name Virtual*`  
`Stop-VM –Name Virtual* -Force`  

**Exportar e Importar maquinas virtuais**
`Export-VM –Name "Virtual Machine 1" –Path C:\VM`  
`Import-VM –Name "VM1" –Path 'C:\VM\413BADFD-E712-4373-8C06-68285BEEE794.XML'`  