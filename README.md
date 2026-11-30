# Desafio-bruteforce-medusa

Nesse desafio vou documentar todo o processo para realizar ataques de força bruta em alguns sistemas vulneráveis.

## Início

Antes de começarmos vamos fazer a enumeração dos pontos vulnerável do nosso alvo, mas para isso temos que definir nosso alvo vale lembra que estou em um ambiente controlado e 
apropriado para esse tipo de teste, dito isto vamos começar.

## Alvo 1

Aqui vamos descobrir o ip da máquina que vai sofrer o ataque.
![Resultado do teste](imagens/pegandoipdoalvo.png)

agora que temos o ip vamos para Kali procurar por brechas na segurança, eu vou procurar por portas mal configuradas nos principais serviços como FTP, SSH, SMBD etc.

![Resultado do teste](imagens/vunerabilidades.png)

Como podemos ver temos algumas brechas, mas as que vamos tentar explorar agora é o FTP.
primeiro temos que verificar se esse serviço está ativo e a forma de autenticação dele
por exemplo o FTP tem Usuário e senha, FTP anônimo, Conta adicional (ACCT) alguns servidores solicitam uma informação adicional de conta e Autenticação por TLS para saber isso 
temos que tentar autenticar para testar.

![Resultado do teste](imagens/Tipodeautenticacao.png)

Como podemos ver o tipo de autenticação configurado nele é de login e senha
com essa informação agora podemos criar o nosso ataque de força bruta então
para começar vamos criar nosso arquivo com o usuários e as senhas que vamos
usar no nosso ataque.

![Resultado do teste](imagens/Arquivosdeusuarioesenha.png)

Agora que temos nossos arquivos de usuário e senha vamos fazer o ataque usando o modulo medusa
que é um bom modulo para esse tipo de ataque

![Resultado do ataque com medusa](imagens/Resultado%20do%20ataque%20com%20medusa.png)

Agora que temos sucesso em descobrir a senha do nosso alvo vamos testar e ver se conseguimos realizar o login
no ftp.

![Entrando no ftp](imagens/entrando%20no%20ftp%20com%20a%20senha%20encontrada.png)

Aproveitando que verificamos as portas abertas lembro que tinha a porta do serviço
SMB aberta então vamos aproveitar e investigar ela também, para começar vamos fazer
uma enumeração para ver os usuários e grupos que encontramos e ver o que podemos usar
sim eu sei que como encontramos o usuário do ftp podíamos testa ele mas como estamos
estudando vamos fazer o passo a passo.

![Resultado do teste](imagens/Enumeracaopt1.png)
![Resultado do teste](imagens/Enumeracaopt2.png)
![Resultado do teste](imagens/Enumeracaopt3.png)

Como vimos nas imagens pegamos bastante informação, mas para esse estudo o que precisamos é o nome do usuário
e o grupo que ele pertence que isso nos ajuda a saber a hierarquia dentro do nosso alvo.
Agora tendo essa informação vamos criar os nossos arquivos de usuário e senha para realizamos o nosso ataque

![Resultado do teste](imagens/ArquvosSMBusersenha.png)

Arquivos criados vamos para o ataque de força bruta

![Resultado do teste](imagens/Ataque%20smb.png)

Como podemos ver o ataque foi bem-sucedido e conseguimos o acesso ao smbclient do nosso alvo.

Agora vamos realizar outro teste vamos ver esse tipo de ataque a um formulário web esse aqui é o nosso alvo.

![Resultado do teste](imagens/DVWA.png)

Nesse teste vou suar a nossa primeira lista de usuário e senha que criamos para o teste do FTP.
Infelizmente os testes não geraram um retorno confiável por tanto esse teste não pode ser considerado
bem sucedido irei colocar as imagens das tentativas.

![Resultado do teste](imagens/tentativa%201%20DVWA.png)
![Resultado do teste](imagens/tentativa%202%20DVWA.png)

Assim encerramos esse desafio obrigado por lê isso!
