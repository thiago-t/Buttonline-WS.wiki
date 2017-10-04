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

### [002] - [Cadastro Inválido]: 30/09/2017 às 17:25

**Description:** Preencher o campo E-mail com dado inválido. É esperado que informe e-mail inválido  e cadastro não seja realizado.

**Pre-conditions:** Inserir e-mail inválido.

**Post-conditions**: Informar "e-mail inválido" e o usuário não poderá concluir cadastro.

**Data required:** e-mail inválido, senha, nome, profissão.


### [003] - [Login Válido]: 30/09/2017 às 17:38

**Description:** Preencher e-mail e senha cadastrado, ingressando no sistema.

**Pre-conditions:** Inserir e-mail e senha cadastrados.

**Post-conditions**: Usuário ingressa no sistema.

**Data required:** e-mail e senha cadastrados.


### [004] - [Login Inválido]: 30/09/2017 às 17:40

**Description:** Preencher e-mail cadastrado e senha incorreta, não permitindo o ingresso no sistema.

**Pre-conditions:** Inserir e-mail cadastrado e senha incorreta.

**Post-conditions**: Usuário não ingressa no sistema.

**Data required:** e-mail cadastrado e senha incorreta.


### [005] - [Função Ajuda]: 30/09/2017 às 17:50

**Description:** Após ingressar no sistema acionar a função ajuda, mostrando as instruções de utilização do sistema.  

**Pre-conditions:** Possuir cadastro no sistema.

**Post-conditions**: Mostrar instruções de utilização do sistema.

**Data required:** e-mail e senha cadastrados

 