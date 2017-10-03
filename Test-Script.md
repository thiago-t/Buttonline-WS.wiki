## [TC001_00] – Título do Caso de Teste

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
| 1. Introduzir e-mail e senha cadastrados.| 1. O usuário deve conseguir acessar o sistema.|

## [TC004] – Login Inválido

### Dados
| | |
| --- |--- |
| **Descrição** | Ao digitar o e-mail e senha incorretos, o sistema deve mandar uma mensagem dizendo que os dados informados estão incorretos, e o usuário não ingressa no sistema|
| **Pré-condições** | Inserir e-mail e senha inexatos.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Introduzir quaisquer dados incorretos.| 1. O usuário não deve conseguir acesso ao sistema.|
| 2. Introduzir quaisquer dados incorretos.| 2. O sistema deve retornar uma mensagem de erro.|
