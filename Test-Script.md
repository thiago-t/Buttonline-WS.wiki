## [TC000_00] – Título do Caso de Teste

### Dados
| |  |
| --- |--- |
| **Descrição** | Descrição resumida dos objetivos, procedimentos e condições especiais, com pré-condições e particularidades que caracterizam os testes.|
| **Pré-condições** | Descrição das pré-condições do teste, indicando quais condições iniciais devem ser respeitadas antes de iniciar o teste. |

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Descrição da ação executada como passo 1 do teste.| 1. Descrição da verificação para saída esperada do sistema após a execução do procedimento 1.|
| 2. Descrição da ação executada como passo 2 do teste. | 2. Descrição da verificação para saída esperada do sistema após a execução do procedimento 2. |
***

## [TC001_00] – Cadastro Válido 04/10/2017 às 00:13

### Dados
| |  |
| --- |--- |
| **Descrição** | Realizar o cadastro de um usuário com o objetivo de possuir acesso sistema.|
| **Pré-condições** | Preencher os campos e-mail, senha, nome e profissão com dados corretos. |

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "teste@s2b.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirme a senha com o valor "123"| |
| 4. Preencher o campo nome com o valor "Thiago"| |
| 5. Preencher o campo profissão com o valor "Tester"| |
| 6. Pressionar o botão "Enviar"| 6. O usuário recebe a mensagem "Seu cadastro foi efetuado com sucesso."|
| 7. Pressionar o botão "OK"| 7. O usuário ingressa no sistema e recebe a mensagem "Olá Thiago".|
***

## [TC002_00] – Cadastro Inválido 04/10/2017 às 00:38

### Dados
| |  |
| --- |--- |
| **Descrição** | Realizar um cadastro com e-mail incorreto com o objetivo de verificar as respostas do sistema|
| **Pré-condições** | Preencher os campos e-mail, senha, nome e profissão com dados incorretos |

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "fulano@gm@il.com"| 1. Informa que o e-mail é inválido|
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirme a senha com o valor "123"| |
| 4. Preencher o campo nome com o valor "fulano"| |
| 5. Preencher o campo profissão com o valor "estudante"| |
| 6. Pressionar o botão "Enviar"| 6. O usuário recebe a mensagem "E-mail inválido" e não realiza o cadastro|

***

## [TC003] – Login Válido 03/10/2017 às 11:55

### Dados
| | |
| --- |--- |
| **Descrição** | Verificar se o usuário consegue obter sucesso ao tentar logar-se no sistema inserindo seus dados conforme cadastrado.|
| **Pré-condições** | Inserir e-mail e senha já registrado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
***

## [TC004] – Login Inválido 04/10/2017 às 00:27

### Dados
| | |
| --- |--- |
| **Descrição** | Ao digitar o e-mail cadastrado e senha incorreta, o sistema deve mandar uma mensagem dizendo "e-mail ou senha estão incorretos", e o usuário não ingressa no sistema|
| **Pré-condições** | Inserir e-mail cadastrado e senha incorreta.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com "brian.roller@hotmail.com",| |
| 2. Preencher o campo senha com "321".| |
| 3. Pressionar o botão "login".| 2. O sistema deve retornar uma mensagem informando que "e-mail ou senha estão incorretos" e não deve acessar o sistema.|
***

## [TC005] – Função Ajuda 04/10/2017 às 00:56

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve acessar o sistema com sua conta cadastrada, selecionar o link de edição e acionar a função ajuda. |
| **Pré-condições** | possuir e-mail e senha cadastrados.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Ajuda".| 4. o usuário visualiza instruções de utilização do sistema.|
***