## Trabalhando com vários SATs
=================    
À partir da versão 7.0.0 da biblioteca E1_SAT, é possível trabalhar com vários SATs em uma mesma máquina ou acessar um mesmo SAT de dois aplicativos comerciais diferentes. Para facilitar a compreensão desses cenários "não usuais", pensem nos seguintes cenários:

<u>**Cenário 01:</u>**   
A empresa utiliza dois aplicativos com um mesmo SAT, em um mesmo computador. Com isso ela tem dois executáveis (com "semáforo" realizado pelos aplicativos) onde o usuário faz a venda de determinados produtos pelo APLICATIVO_01 e, conforme o produto ou necessidade, executa “ALT-TAB” e faz a venda pelo APLICATIVO_02. Todo esse processo é realizado no mesmo SAT, que está plugado no computador com dois executáveis que instanciam em tempo de compilação (não dinamicamente) a mesma biblioteca, no mesmo PATH, com o mesmo arquivo de configuração.

![SATMulti01](https://user-images.githubusercontent.com/78883867/119704760-678d0400-be2e-11eb-838a-1b8c4a3f61e7.png)
  
<u>**Cenário 02:</u>**  
A empresa possui na máquina três executáveis e três SATs, cada um em uma porta USB da máquina. Cada executável carrega a biblioteca do seu respectivo SAT em diferentes paths, cada um com seu próprio arquivo de configuração.  Dependendo do produto dentro do estabelecimento, ele executa “ALT-TAB” e usa um aplicativo comercial específico para fazer a venda.

![SATMulti02](https://user-images.githubusercontent.com/78883867/119704762-68259a80-be2e-11eb-9abd-55c2e9743652.png)

### Para comportar estes cenários, foram realizadas as seguintes alterações:
* A biblioteca libera a porta do SAT após o envio de comandos;
* É possível escolher com qual SAT a biblioteca vai se comunicar, configurando "bus" e "port" (funciona com SmartSAT e satGo) ou escolher com qual SAT a biblioteca vai se comunicar, selecionando o número de série do equipamento (funciona somente com SmartSAT).


### Para viabilizar o uso, foram implementados os seguintes métodos na biblioteca: 
* <u>HabilitarConexaoContinua:</u> A biblioteca mantém a conexão com a USB e a porta associada a aplicação.
* <u>DesabilitarConexaoContinua:</u> A biblioteca fecha a conexão com a USB depois de cada comando usado.
* <u>FiltraSATNumSerie(numero_serie):</u> Configura o número de série a ser usado pela biblioteca.
* <u>FiltraSATUsb(bus,port):</u> Configura a porta USB a ser usada pela DLL.
* <u>ListAvailableSatAsJson():</u> Retorna um JSON com todos os dispositivos SAT conectados no computador, usando estes dados para configurar o USB e PORT da função anterior.
* <u>Exemplo de retorno:</u> [{"device":"SatGo","bus":1,"port":1},{"device":"SmartSat","bus":1,"port":4,"serial":"900021403"}.


Juntamente com as alterações na biblioteca, para comportar essas alterações é necessário utilizar o arquivo "sat-config.ini", salvo no mesmo diretório onde a biblioteca está localizada:


### Arquivo sat-config.ini:  
```
[Logging]
# Aceita info, debug e trace
#level = trace
# Onde escrever o log
#file = ./sat.log

[Connection]
# Usar conexao continua com o dispositivo aceita true ou false
#continuous = true
# Hub onde o dispositivo esta conectado
#hub = 2

# Porta onde o dispositivo esta conectado
#port = 1

#Serial do dispositivo sem digito verificador 
#serial = 900021403
```

Essas features também podem atender a cenários como:
* 1 SAT ser usado por n aplicações, selecionadas com um alt-tab;
* n SATs e n aplicações, onde cada aplicação pode acessar um SAT diferente;
* 1 aplicação usar n SATs (nesse caso pode ser feito somente da primeira forma, alterando os SATs de forma dinâmica pelo sistema).


### Documentação detalhada:
=================  
[Documentação](https://elgindevelopercommunity.github.io/group__g2.html#details)


E lembre-se: Qualquer dúvida você pode entrar em contato conosco através do telefone 0800 703 0337 ou abrir um chamado online em https://elginbematech.com.br/chamado.

Abraço e até a próxima,  
Equipe Elgin Developers Community  
