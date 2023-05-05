## Passo 1
Identificar se o equipamento está com algum dos empecilhos abaixo: 

* Data e hora errada (horário de verão);  
* Cupom pendente de transmissão;  
* Falta de comunicação com a SEFAZ; 
* Com algum tipo de bloqueio (Contribuinte, Autônomo ou SEFAZ).  

Caso apresente algum dos erros acima, o equipamento não irá receber a atualização!

## Passo 2
Identificar se o SAT está comunicando com a dll antiga ou a nova.  

Como identificar? 

**<ins>DLL Antiga:</ins>** O SAT aparece no gerenciador de dispositivos com uma porta COM simulada. Ex: _Elgin SAT(COM4)_

![image](https://user-images.githubusercontent.com/78883867/215756309-390113ad-7f03-4ab2-a685-d138300beb86.png)



**<ins>DLL Antiga:</ins>** O SAT aparece no gerenciador de dispositivos em "Dispositivos de Barramento Serial Universal" como _"Gadget Serial v2.4"._

![image](https://user-images.githubusercontent.com/78883867/215756371-7acc77ca-895d-4d22-8abc-b9314c9e7c68.png)


### Identifiquei, e agora? 
Se o seu SAT esta com a DLL antiga, siga para o **passo 3**. Caso esteja com a DDD nova, pule para o **passo 4**.   


## Passo 3
Os SATs com a DLL antiga se comunica com o **"Software de Ativação Linker":**

![image](https://user-images.githubusercontent.com/78883867/215760094-d1230855-b9f1-481e-9017-0c4e63231200.png)




Caso não haja nenhum empecilho com relação ao SAT conforme solicitado no passo 1, extraia o log do equipamento clicando em **"Funções"**, em seguida escolha **"Log"**. 

**_Atenção! A extração do log é um item crucial para monitorarmos o processo de atualização._**  
  

![image](https://user-images.githubusercontent.com/78883867/215762759-814b8855-2713-45d0-9917-616db1f3a581.png)



Em **"Modulo Ativado"** marque **"SIM"**, digite o código de ativação e clique em **"Enviar"**.

![image](https://user-images.githubusercontent.com/78883867/215763673-5442f7fa-1f39-4eba-9ab6-5ab471e1ba5f.png)


Após gerar, clique em **"Salvar"** e salve o log com o numero de serie do equipamento seguido da palavra **"Antes"**. Neste cenário específico será necessário extrair o log <ins>antes e depois da tentativa de atualização.</ins>

![image](https://user-images.githubusercontent.com/78883867/215767711-8b438a7e-27cd-4b1f-b76d-146909e6d2fd.png)

  
Após salvar o log, vamos para o processo de atualização. Selecione **"Funções"**, e em seguida **"Atualizar SAT"**.   

![image](https://user-images.githubusercontent.com/78883867/215767802-2ad82d4d-9989-4e92-b3a5-3f74d0edc5d7.png)
  


Nesse momento o equipamento entrará em modo de atualização, podendo demorar até <ins>**10 minutos**</ins> até a mensagem de retorno.  
  
Caso o retorno seja de **ATUALIZADO COM SUCESSO**, espere o equipamento reiniciar, reinicie o Software de Ativação Linker, extraia um novo log e salve novamente com o numero de série, mas agora seguido da palavra **"Depois"**. Ex:

![image](https://user-images.githubusercontent.com/78883867/215768215-ecbb773b-4297-4947-8da1-8eecafdc4713.png)
  


Caso apresente algum erro, reinicie o SAT e o Software de Ativação Linker, e extraia um novo log e salve novamente com o numero de série, mas agora seguido da palavra **"Depois"**. Ex:

![image](https://user-images.githubusercontent.com/78883867/215768382-9c12d9bd-757e-4ae8-810f-f64d3d3d2d20.png)
  


Acesse o link [encurtador.com.br/aijGW](https://bityli.com/puf3d), selecione a pasta correspondente ao resultado da sua atualização (com sucesso ou com erro) crie uma pasta com o numero de série do equipamento, e salve os logs dentro dela. Em seguida, informe no grupo de Whatsapp o resultado do teste de atualização.  

* Link para o grupo: https://chat.whatsapp.com/EL1WhtuiL015TAinKUZ7RV  
  

## Passo 4
O SAT com a DLL nova se comunica com o software **"Elgin Tools"**. Para download [Clique Aqui!](https://github.com/ElginDeveloperCommunity/SAT/blob/master/Elgin/SMART%20SAT/Ativador/AtivadorSmartSATElgin_v1.1.12.exe) 

![image](https://user-images.githubusercontent.com/78883867/215769069-0905d30c-8f26-4807-9000-66f9cbe6768e.png)



Instale o software, e ao finalizar, abra-o. Selecione **"SAT"**, marque como **"Já Ativado"**, e clique em **"Proximo"**.

![image](https://user-images.githubusercontent.com/78883867/215769285-e8d45092-2270-4876-aa46-34db8d9d556a.png)
  


Em seguida, digite o **"Código de ativação"** do SAT, e selecione **"ENTRAR"**. 

![image](https://user-images.githubusercontent.com/78883867/215769523-03455773-0624-4834-a4d6-47d43842bbc0.png)  
  

Confira se o aparelho está conectado a internet, sem bloqueios e sem cupons pendentes de transmissão. Caso esteja com algum problema, acione nosso suporte no grupo do Whatsapp para analise! Nesse [link](https://chat.whatsapp.com/Dx3ktBdDPL8DfdkVNk0Ogl).

![image](https://user-images.githubusercontent.com/78883867/215770362-f4079b2e-5238-4f0c-8059-b7861f059d54.png)  
  

Caso não haja nenhum empecilho, extraia o log do equipamento clicando em **"Histórico"** e depois **"Atualizar"** para gerar o log. 

**_Atenção! A extração do log é um item crucial para a realização desse estudo de atualização._**  

![image](https://user-images.githubusercontent.com/78883867/215771865-f3a16d15-7926-4b8c-bb39-e48cc5b541db.png)  
![image](https://user-images.githubusercontent.com/78883867/215771908-9e2aaf9d-8f26-4697-bfd1-872bea5081be.png)  

  
Após gerar, clique em **"Salvar Histórico"** e salve o log com o numero de serie do equipamento seguido da palavra **"Antes"**. Nesse cenário específico é necessário extrair o log antes e depois da tentativa de atualização:  

![image](https://user-images.githubusercontent.com/78883867/215772123-fa4b8af0-a77c-457f-9622-f2d7a73a14bd.png)
  
  
Após extrair e salvar o Log, vamos para o processo de atualização. No menu inferior, selecione a opção **"Atualização"** e clique em **"Verificar"**:   

![image](https://user-images.githubusercontent.com/78883867/215772292-8480e76e-f46e-4e20-b97e-cfd9fb43c9bb.png)  
  

Nesse momento o equipamento entrará em modo de atualização, podendo demorar até <ins>**10 minutos**</ins> para finalizar o processo.  


Caso o retorno seja de **ATUALIZADO COM SUCESSO**, espere o equipamento reiniciar, reinicie o software Elgin Tools, extraia um novo log e salve novamente com o numero de série, mas agora seguido da palavra **"Depois"**. Ex: 

![image](https://user-images.githubusercontent.com/78883867/215773851-a61f09f8-499a-463b-b3a6-468d24928d78.png)  
  

Caso apresente algum erro, reinicie o SAT e o software Elgin Tools, e extraia um novo log e salve novamente com o numero de série, mas agora seguido da palavra **"Depois"**. Ex:

![image](https://user-images.githubusercontent.com/78883867/215773957-66e114b6-66cf-4be7-b19f-940f1bee1aab.png)



Acesse o link [encurtador.com.br/aijGW](https://bityli.com/puf3d), selecione a pasta correspondente ao resultado da sua atualização (com sucesso ou com erro) crie uma pasta com o numero de série do equipamento, e salve os logs dentro dela. Em seguida, informe no grupo o resultado do teste de atualização.    

* Link para o grupo: https://chat.whatsapp.com/EL1WhtuiL015TAinKUZ7RV    

Qualquer dúvida, mande uma mensagem na [Comunidade Elgin Lounge](https://chat.whatsapp.com/Dx3ktBdDPL8DfdkVNk0Ogl) e vamos te ajudar!