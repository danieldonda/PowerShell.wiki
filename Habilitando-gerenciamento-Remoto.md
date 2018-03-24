Para trabalhar com execuções remotas você deve antes habilitar o gerenciamento remoto.
Execute o PowerShell como administrador e execute o cmdlet.  

`Enable-PSRemoting`  

Você será prontificado a responder uma série de opções sobre configurações do Winrm e do mdlet **“Set-PSSessionConfiguration"**  
E deve escolher entre as opções Y para (Sim), A para (Sim para Todos), N para (Não) e L para (Não para todos).

Muitos fatores podem bloquear o seu acesso ao servidor remoto, a rede, o Firewall do Windows e principalmente se seu computador não fizer parte da rede do domínio. Nesse caso você provavelmente terá que adicionar seu computador a lista de computadores confiáveis no gerenciamento do Winrm. Execute o seguinte comando no prompt de comando (Não no.
PowerShell).  
`winrm set winrm/config/client @{TrustedHosts="ComputadorRemoto"} `  