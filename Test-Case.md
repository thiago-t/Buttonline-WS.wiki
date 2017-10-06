### [Test Case ID] - [Test Case Name]:

**Description:** [Describe the logical condition that the Test Case evaluates. Include the expected result.]

**Pre-conditions:** [List conditions that must be true before this Test Case can start.]

**Post-conditions**: [List conditions that should be true when this Test Case ends.]

**Data required:** [Identify the type of data required for this Test Case.]
***

### [001] - [Cadastro Válido]: 30/09/2017 às 17:15

**Description:** Preencher o E-mail, senha, nome e profissão corretamente, realizando um novo cadastro.

**Pre-conditions:** Usuário deve possuir e-mail válido.

**Post-conditions**: Usuário deve ser capaz de logar no sistema.

**Data required:** e-mail, senha, nome, profissão.
***

### [002] - [Cadastro Inválido]: 30/09/2017 às 17:25

**Description:** Preencher o campo E-mail com dado inválido. É esperado que informe e-mail inválido  e cadastro não seja realizado.

**Pre-conditions:** Inserir e-mail inválido.

**Post-conditions**: Informar "e-mail inválido" e o usuário não poderá concluir cadastro.

**Data required:** e-mail inválido, senha, nome, profissão.
***

### [003] - [Login Válido]: 30/09/2017 às 17:38

**Description:** Preencher e-mail e senha cadastrado, ingressando no sistema.

**Pre-conditions:** Inserir e-mail e senha cadastrados.

**Post-conditions**: Usuário ingressa no sistema.

**Data required:** e-mail e senha cadastrados.
***

### [004] - [Login Inválido]: 30/09/2017 às 17:40

**Description:** Preencher e-mail cadastrado e senha incorreta, não permitindo o ingresso no sistema.

**Pre-conditions:** Inserir e-mail cadastrado e senha incorreta.

**Post-conditions**: Usuário não ingressa no sistema.

**Data required:** e-mail cadastrado e senha incorreta.
***

### [005] - [Função Ajuda]: 30/09/2017 às 17:50

**Description:** Após ingressar no sistema acionar a função ajuda, mostrando as instruções de utilização do sistema.  

**Pre-conditions:** Possuir cadastro no sistema.

**Post-conditions**: Mostrar instruções de utilização do sistema.

**Data required:** e-mail e senha cadastrados
***

### [006] - [Cadastro de e-mail já registrado]: 06/10/2017 às 02:01

**Description:** Preencher com um E-mail já registrado, senha, nome e profissão corretamente, a fim de realizar um novo cadastro.

**Pre-conditions:** Possuir um e-mail cadastrado no sistema.

**Post-conditions**: O sistema deve mandar uma mensagem informando que o e-mail já está registrado.

**Data required:** E-mail cadastrado.
***

### [007] - [Cadastro com senhas distintas]: 06/10/2017 às 02:11

**Description:** Preencher o E-mail, senha, nome e profissão corretamente, na tentativa de realizar um novo cadastro.

**Pre-conditions:** Inserir senhas diferentes.

**Post-conditions**: O sistema deve mandar uma mensagem informando que as senhas não conferem.

**Data required:** Senhas desiguais.
***

### [008] - [Cadastro com senhas em branco]: 06/10/2017 às 02:17

**Description:** Preencher apenas E-mail, nome e profissão corretamente, deixando de fora as senhas.

**Pre-conditions:** Inserir e-mail, nome e profissão.

**Post-conditions**: O sistema deve mandar uma mensagem informando que as senhas são obrigatórias.

**Data required:** Senhas em branco.
***

### [009] - [Cadastro com e-mail em branco]: 06/10/2017 às 02:24

**Description:** Preencher apenas senha, nome e profissão corretamente, deixando de fora o e-mail.

**Pre-conditions:** Inserir senha, nome e profissão.

**Post-conditions**: O sistema deve mandar uma mensagem informando que o e-mail é obrigatório.

**Data required:** E-mail em branco.
***

### [010] - [Cadastro com nome em branco]: 06/10/2017 às 02:36

**Description:** Preencher apenas e-mail, senha e profissão corretamente, deixando o nome em branco.

**Pre-conditions:** Inserir e-mail, senha e profissão.

**Post-conditions**: O sistema deve mandar uma mensagem informando que o nome é obrigatório.

**Data required:** Nome em branco.
***

### [011] - [Função criar button]: 06/10/2017 às 02:41

**Description:** Após ingressar no sistema acionar a função "Novo Button", sendo direcionado para a tela de edição. 

**Pre-conditions:** ter acesso ao sistema.

**Post-conditions**: O usuário é direcionado para tela de edição.

**Data required:** usuário e senha cadastrados.
***

### [012] - [Impressão com quantidade positiva]: 06/10/2017 às 02:52

**Description:** Na tela de edição de button, inserir valores positivos na quantidade de impressão e imprimir, gerando o documento de impressão. 

**Pre-conditions:** ter acesso ao sistema e ter criado um button.

**Post-conditions**: é gerado um documento de impressão.

**Data required:** usuário e senha cadastrados.
***

### [013] - [Impressão com quantidade negativa]: 06/10/2017 às 03:00

**Description:** Na tela de edição de button, inserir valor negativo na quantidade de impressão, gerando uma mensagem que "Quantidade é inválida"
**Pre-conditions:** ter acesso ao sistema e ter criado um button.

**Post-conditions**: não gera um documento para impressão.

**Data required:** usuário e senha cadastrados.
***

### [014] - [Impressão com quantidade nula]: 06/10/2017 às 03:06

**Description:** Na tela de edição de button, inserir valor nulo na quantidade de impressão, gerando uma mensagem que "Quantidade é inválida"
**Pre-conditions:** ter acesso ao sistema e ter criado um button.

**Post-conditions**: não gera um documento para impressão

**Data required:** usuário e senha cadastrados.
***

### [015] - [Impressão com tamanho A6]: 06/10/2017 às 03:12

**Description:** Na tela de edição de button, selecionar A6 para o tamanho da folha e imprimir, gerando o documento de impressão. 

**Pre-conditions:** ter acesso ao sistema e ter criado um button.

**Post-conditions**: é gerado um documento de impressão.

**Data required:** usuário e senha cadastrados.
***

### [016] - [Alterar idioma]: 06/10/2017 às 03:19

**Description:** Na tela de edição de button, alterar idioma do sistema, alterando o idioma do sistema. 

**Pre-conditions:** ter acesso ao sistema e ter criado um button.

**Post-conditions**: Idioma do sistema é alterado.

**Data required:** usuário e senha cadastrados.
***

### [017] - [Inserir imagem]: 06/10/2017 às 03:26

**Description:** Na tela de edição de button, realizar o upload de uma imagem do computador, adicionando uma imagem ao button. 

**Pre-conditions:** ter acesso ao sistema, ter criado um button e possuir uma imagem no computador.

**Post-conditions**: É adicionado a imagem ao button criado.

**Data required:** usuário e senha cadastrado e um arquivo de imagem no computador.
*** 
 