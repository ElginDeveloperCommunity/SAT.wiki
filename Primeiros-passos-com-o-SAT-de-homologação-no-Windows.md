Nessa FAQ, veremos os primeiros passos com o SAT de homogação da elgin, como [instalação](https://github.com/ElginDeveloperCommunity/SAT/wiki/Primeiros-passos-com-o-SAT-de-homologa%C3%A7%C3%A3o-no-Windows#instala%C3%A7%C3%A3o-do-sat), [ativação](https://github.com/ElginDeveloperCommunity/SAT/wiki/Primeiros-passos-com-o-SAT-de-homologa%C3%A7%C3%A3o-no-Windows#ativa%C3%A7%C3%A3o-e-vincula%C3%A7%C3%A3o-de-assinatura), vinculação da assinatura e onde encontrar a [documentação](https://github.com/ElginDeveloperCommunity/SAT/wiki/Primeiros-passos-com-o-SAT-de-homologa%C3%A7%C3%A3o-no-Windows#documenta%C3%A7%C3%A3o)do equipamento para homologar no sistema de vendas

## INSTALAÇÃO DO SAT
1 - Para instalação, precisa acessar o nosso github e baixar o driver do SAT e o nosso software de testes elgin tools
2 - Você deve [instalar o driver](https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Drivers) de acordo com a versão do seu sistema (x86 ou x64)

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/e8b4d261-75ef-466d-aed6-e15911bdab42)

3 - Em seguida, copie a dllsat.dll da pasta C:\Program Files (x86)\satelgin 8.0.2\lib (ou C:\Program Files\satelgin 8.0.2\lib) e cole na pasta da sua aplicação. 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/d775aff8-d0b6-45be-9f1e-26e501a1aa21)

4 - Lembrando que com esse novo driver, o SAT para de se comunicar via PORTA COM (como era nos drivers antigos) e sobe como USB direto

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/e82bbd28-8136-4cbd-ab4b-e41b6cc70a65)

5 - Por esse motivo, não se comunica mais com o ativador antigo, mas sim com o Elgin tools, que voce pode baixar [Clicando Aqui!](https://github.com/ElginDeveloperCommunity/SAT/blob/master/Elgin/SMART%20SAT/Ativador/AtivadorSmartSATElgin_v1.1.12.exe)

6 - Após instalar o SAT e o elgin tools, podemos realizar a ativação do SAT e a vinculação da assinatura dele ao sistema de vendas.

7 - Atenção! Caso seu equipamento já esteja ativado, pule o processo de ativação e vinculação de assinatura

## ATIVAÇÃO E VINCULAÇÃO DE ASSINATURA
O primeiro passo para ativar um SAT, é vincular o numero de série dele na SEFAZ. Quando o equipamento é de produção, quem faz a vinculação é o cliente ou a contabilidade, mas quando o equipamento é de homologação, é a fabricante que faz a vinculação na SEFAZ. Nesses casos, basta acionar um dos contatos abaixo no Whatsapp, informar o modelo e o numero de série e solicitar a vinculação do SAT.

Contatos: [Felipe](wa.me/5511999560200), [Juliana](wa.me/5511955800001), [Richard](wa.me/5511987622112), [Thais](wa.me/5511999560200)

**ATIVAÇÃO**

1 - Após o SAT estar vinculado na sefaz, abra o elgin tools, selecione SAT e marque como NÃO ATIVADO. Em seguida, selecione a opção PROXIMO

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/8207a5bb-c9ba-4292-a225-7972544dcf14)

2 - Após comunicar, o SAT irá subir algumas informações na tela, como status, se esta ou não conectado a rede, e se tem atualizações pendentes. A informação principal é o de rede, onde mostra se tem ou não um cabo de rede conectado a ele (não necessariamente indica que ele esta conectando com a SEFAZ, pois isso depende das portas de redes 80 e 443 TCP e 123 UDP estarem liberadas no firewall e no roteador

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/ccdf4355-e3d0-4143-9a75-4cefe58f2215)

3 - Caso a rede esteja liberada para comunicação, selecione a opção ATIVAÇÃO no menu INFERIOR, e em seguida preencha os dados para ativação. 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/315474dc-9d7e-4505-bc37-76057182da53)

4 - Os dados para ativação e vinculação da assinatura de SATs de homologação [estão aqui!](https://github.com/ElginDeveloperCommunity/SAT/blob/master/Elgin/SMART%20SAT/Ativador/ELGIN_Dados%20para%20ativa%C3%A7%C3%A3o%20e%20uso%20em%20Homologa%C3%A7%C3%A3o.txt)

5 - Após clicar em ATIVAÇÃO, preencha os dados (dados no link acima) e clique em ATIVAR. Por padrão, usamos o código 123456789 para ativar o SAT

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/dd56c011-2c5b-4752-9dce-c3cbf0f0f96a)

6 - Caso esteja tudo OK, seu equipamento retornará a mensagem de ATIVADO CORRETAMENTE. Nesse caso é só partir para a vinculação da assinatura. Caso a ativação apresente algum erro, acione um dos contatos passados anteriormente! 


**VINCULAÇÃO DA ASSINATURA**

1 - Após ativar o seu equipamento, selecione no menu inferior a opção VINCULAÇÃO

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/a10f7748-47a9-4793-b9a8-3431d58f46b3)

2 - Preencha os dados de acordo com o que foi passado anteriormente e selecione SALVAR

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/1967766a-9810-4181-8d44-a8f73496d429)

3 - Caso esteja tudo OK, seu equipamento retornará a mensagem de VINCULADO COM SUCESSO. Nesse caso é só partir o passo de testes no equipamento. Caso a vinculação apresente algum erro, acione um dos contatos passados anteriormente! 

## TESTES NO SAT COM O ELGIN TOOLS

1 - Como acabou de ativar o seu SAT, feche o elgin tools e abra-o novamente para agora acessa-lo como SAT ativado

2 - Para isso, selecione SAT, marque SIM sobre o questionamento de ativação e clique em PROXIMO

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/7bb6dc19-c762-43a1-a814-a5dc493b0668)

3 - Digite o código de ativação escolhido para o SAT e clique em ENTRAR. Caso não lembre o código, faça o reset acompanhando o passo a passo de [Trocar código de ativação](https://github.com/ElginDeveloperCommunity/SAT/wiki/Smart-SAT-%E2%80%90-Trocar-c%C3%B3digo-de-ativa%C3%A7%C3%A3o)

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/784c5aa9-8b78-4e08-a942-7e24b2d3d06b)

4 - Ok, agora vamos emitir uma VENDA TESTES com o SAT, utilizando um XML DE TESTES, Caso queira utilizar o mesmo XML, [Clique Aqui](https://drive.google.com/file/d/15pwkhKimNBYApueTqf_Yzz-AOiX9WQbu/view?usp=sharing)

5 - No elgin tools, selecione a opção Enviar Dados venda, e clique nos 3 pontinhos para importar o arquivo XML

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/d57d804a-fc4f-405e-adc7-ac4682836eab)

6 - Selecione o arquivo na pasta onde salvou, e clique em ENVIAR 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/9e98453d-682a-4d50-bec4-079f4b7a5a07)

7 - Aqui ele emitiu com sucesso, apenas com um alerta sobre o layout de XML que não é o mais atual, porém não interfere na venda. isso significa que seu equipamento esta pronto para realizar vendas TESTES pelo PDV, basta fazer a integração usando a documentação do proximo topico.

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/f1f44e5a-c3ce-4153-be6b-136c9f7d276b)

8 - Caso apresente algum erro, você pode extrair o log do SAT e analisar seguindo o passo a passo da FAQ [Extraindo log do SAT](https://github.com/ElginDeveloperCommunity/SAT/wiki/Extraindo-log-do-SAT)

## DOCUMENTAÇÃO
Abaixo temos a documentação do SAT para que possa usa-la na integração com o seu PDV

* Documentação da dll: https://elgindevelopercommunity.github.io/group__g2.html#gad4a90343e6150d00b8f80a35e105ff4c
* Exemplos: https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Exemplo/C%23
* Pagina geral de SAT no github: https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT



`FAQ criada em 02/10/23 por R.S`
