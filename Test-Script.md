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


## [TC003] – Login Válido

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

## [TC004] – Login Inválido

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
