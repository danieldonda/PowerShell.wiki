No Windows Server 2012 é possível habilitar o acesso ao Windows **PowerShell via WEB** com o recurso PowerShell Web Access. 
Com essa facilidade você pode administrar os servidores a partir de qualquer dispositivo com acesso à Internet e que possua um navegador compatível.

* Internet Explorer nas versões 8.0 ou superior
* Mozilla Firefox 10.0.2 ou superior
* Google Chrome 17.0.963.56m for Windows
* Apple Safari 5.1.2 for Windows e para Mac OS

Você pode usar dispositivos móveis desde que possuam sistemas e browsers compatíveis.
* Windows Phone 7 ou superior
* Android 2.2.1 ou superior
* Apple Safari for iPhone ou IPad 2

Tenho certeza que você irá gostar desse recurso.

## Instalação e configuração do PSWA

Faça a instalação da feature Windows PowerShell Web Access. 

`Install-WindowsFeature WindowsPowerShellWebAccess –IncludeManagementTools`  

É necessário um certificado digital para acessar o site que executará o PSWA, ou se você estiver usando um ambiente de teste, você pode usar o comando que irá usar um certificado de teste também.
Se acaso você já instalou a aplicação, desinstale usando o comando **unistallPswaWebApplication** e em seguida instale novamente.

`Install-PswaWebApplication –webApplicationName PSWA –useTestCertificate`  

Após a instalação do recurso é necessário conceder acesso e você pode fazê-lo usando o comando:  
`Add-PswaAuthorizationRule –UserName dominio\usuário –ComputerName * -ConfigurationName microsoft.powershell`  

Exemplo:  
`Add-PswaAuthorizationRule -UserName Contoso\Administrator -ComputerName * -ConfigurationName microsoft.powershell`  

Para maiores detalhes sobre os parâmetros do cmdlet **Add-PswaAuthorizationRule** use o comando:
Show-Command Add-PswaAuthorizationRule.

Após as configurações você pode acessar o PSWA usando a seguinte URL:
https://nome_do_servidor/pswa 


