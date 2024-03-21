Olá parceiro de software Elgin Bematech,


Nessa wiki iremos avaliar algumas causas para a mensagem de "Erro de Comunicação" entre o PDV/Computador local e o equipamento SmartSAT Elgin.
> Nota: Essa documentação será atualizada sempre que surgirem informações relevantes sobre o assunto.


### Cenário 01: Driver de comunicação USB desatualizado:
* Como resolver? Apenas garanta que o PDV está utilizando a versão mais atualizada de driver e biblioteca de comunicação. Você pode encontrá-los [aqui](https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Bibliotecas%20Windows) para ambiente Windows, [aqui](https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Bibliotecas%20Linux) para Linux e [aqui](https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Biblioteca%20Android) para Android.

### Cenário 02: As configurações de energia do computador estão causando a hibernação/suspensão da porta USB:
* Altere as configurações de USB da máquina para impedir que ocorra a suspensão da porta USB. O modo de fazer isso em ambientes Windows difere ligeiramente entre as versões, mas o caminho padrão é o seguinte:

1. Em casos onde a opção "Configuração de suspensão seletiva USB" em "Opções de Energia" está habilitada.
   - Clique em "Iniciar", digite "Opções de Energia" na caixa de pesquisa, depois clique em "Opções de Energia" na lista retornada.
   - Clique em "Alterar configurações do plano" para todos os planos de energia selecionados
   - Clique em "Alterar configurações de energia avançadas". 
   - Expanda "Configurações USB" e depois "Configuração de suspensão seletiva USB" e altere a configuração para "Desabilitado" para todas os planos disponíveis. 
   - Clique em OK na janela "Configurações de Energia" e clique em "Salvar alterações" na janela "Editar Configurações do Plano".

2. Casos onde a configuração "O computador pode desligar o dispositivo para economizar energia" no Gerenciador de Dispositivos está habilitada:
   - Clique em "Iniciar", digite "Gerenciador de dispositivos" na caixa pesquisar e clique em  "Gerenciador de Dispositivos" na lista retornada. <sup>(Dica ninja: Faça a combinação de teclas "Windows+R" para abrir a caixa "Executar", digite "devmgmt.msc" e aperte enter)</sup>.
   - Clique para expandir "USB Root Hub" e clique na guia "Gerenciamento de Energia";
   - Desmarque a opção "O computador pode desligar o dispositivo para economizar energia" e clique em OK;
     - Obs: Você pode ver várias listagens para USB Root Hub, desmarque essa opção para todos os USB Root Hubs.
   - Feche o Gerenciador de dispositivos e reinicie o computador.


E lembre-se: Qualquer dúvida você pode entrar em contato direto com os especialistas, a lista e contatos está em https://www.elgin.com.br/automacao/developers/suporte-tecnico.


Abraço e até a próxima,  
Equipe Elgin Developers Community