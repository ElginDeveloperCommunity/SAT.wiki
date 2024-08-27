**WINDOWS**

Na pasta onde se encontra a DLL, crie um arquivo **log.txt**

Pesquise na barra do Windows por "**Variáveis de ambiente**"

Em "**Variáveis de usuario para... **" clique em **NOVO**, e preencha da seguinte forma:

Primeiro, para criar o nível do log...

![image](https://github.com/user-attachments/assets/82d2dd60-0c33-494c-9c95-4412e6a8fccb)

Agora, para indicar o caminho do LOG

![image](https://github.com/user-attachments/assets/883f0bd4-7446-4aca-9a0d-59bf48862884)


Variavel: LOG_FILE_SAT       / Valor: caminho do arquivo .txt

Variavel: LOG_LEVEL_SAT   / Valor: Trace

![image](https://github.com/user-attachments/assets/03aa8d77-3e9f-47d2-917b-edc9a82e471b)





**LINUX**

Cria um arquivo na mesma pasta que se encontra a biblioteca. O nome do arquivo precisa ser **sat-config.ini**. Dentro do arquivo, cole a informação abaixo: 

`[Logging]`
`# Aceita info, debug e trace`
`level = trace`
`# Onde escrever o log`
`file = /tmp/sat.log`

Ficando da seguinte forma: 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/98aa9690-148c-4fd5-a44f-37c30a880a94)


Após criar o arquivo e colar as informações, dê permissão 777 para a biblioteca e o arquivo .ini
____________________________________________________________________________________________________________________________________

IMPRESSORA

Para gerar o log da dll E1 Impressora no Linux, use o comando abaixo, seguido do caminho que é para ser gerado o arquivo .texto (_lembrando que o caminho nao deve ter espaços_):

export E1_LOG=caminho_da_pasta/nome_do_arquivo.txt

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/f880503f-14c7-4876-bb71-87f9694747e4)

Obs: 

E1_LOG = Usada para definir o caminho de um arquivo para gravação do log

E1_LOG_PATH = Usada para definir uma pasta para gerar logs separados por dia
