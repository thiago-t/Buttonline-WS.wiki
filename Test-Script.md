## [TC000_00] – [Título do Caso de Teste]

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

## [TC001] – [Cadastro Válido] 04/10/2017 às 00:13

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

## [TC002] – [Cadastro Inválido] 04/10/2017 às 00:38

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

## [TC003] – [Login Válido] 03/10/2017 às 11:55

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

## [TC004] – [Login Inválido] 04/10/2017 às 00:27

### Dados
| | |
| --- |--- |
| **Descrição** | Ao digitar o e-mail cadastrado e senha incorreta, o sistema deve mostrar uma mensagem dizendo "e-mail ou senha estão incorretos", e o usuário não ingressa no sistema|
| **Pré-condições** | Inserir e-mail cadastrado e senha incorreta.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com "brian.roller@hotmail.com",| |
| 2. Preencher o campo senha com "321".| |
| 3. Pressionar o botão "login".| 3. O sistema deve retornar uma mensagem informando que "e-mail ou senha estão incorretos" e não deve acessar o sistema.|
***

## [TC005] – [Função Ajuda] 04/10/2017 às 00:56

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
| 5. Pressionar o botão "Ajuda".| 5. o usuário visualiza instruções de utilização do sistema.|
***

## [TC006] – [Cadastro de e-mail já registrado] 05/10/2017 às 17:26

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve tentar se cadastrar com um e-mail já registrado, assim o sistema informa que o e-mail já está em uso.|
| **Pré-condições** | Inserir e-mail já cadastrado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirmar senha com o valor "123"| |
| 4. Preencher o campo nome com o valor "Brian"| |
| 5. Preencher o campo profissão com o valor "Tester"| |
| 6. Pressionar o botão "Login"| 6. O sistema deve informar que o e-mail já está registrado.|
***

## [TC007] – [Cadastro com senhas distintas] 05/10/2017 às 17:34

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve tentar se cadastrar com senhas diferentes, assim o sistema informa que as senhas não conferem.|
| **Pré-condições** | Inserir senhas diferentes.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "fernandinho@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirmar senha com o valor "456"| |
| 4. Preencher o campo nome com o valor "Fernando"| |
| 5. Preencher o campo profissão com o valor "Surfista"| |
| 6. Pressionar o botão "Login"| 6. O sistema deve informar que as senhas não conferem.|
***

## [TC008] – [Cadastro com senhas em branco] 05/10/2017 às 17:41

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve tentar se cadastrar sem preencher o campo das senhas, e assim o sistema informa ao usuário que ele deve preencher o campo 'Senha'.|
| **Pré-condições** | Inserir todos os dados, exceto senhas.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "fernandinho@hotmail.com"| |
| 2. Deixar o campo da senha vazio| |
| 3. Deixar o campo de confirmar senha em branco| |
| 4. Preencher o campo nome com o valor "Fernando"| |
| 5. Preencher o campo profissão com o valor "Surfista"| |
| 6. Pressionar o botão "Login"| 6. O sistema deve avisar que o usuário não informou nenhuma senha.|
***

## [TC009] – [Cadastro com e-mail em branco] 05/10/2017 às 17:48

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve tentar se cadastrar sem inserir nenhum e-mail, e assim o sistema informa ao usuário que ele deve preencher o campo 'E-mail'.|
| **Pré-condições** | Inserir todos os dados, exceto e-mail.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Deixar o campo e-mail sem nenhum valor.| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirmar senha com o valor "123"| |
| 4. Preencher o campo nome com o valor "Fernando"| |
| 5. Preencher o campo profissão com o valor "Surfista"| |
| 6. Pressionar o botão "Login"| 6. O sistema deve avisar que o usuário não informou nenhum e-mail.|
***

## [TC010] – [Cadastro com nome em branco] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário deve tentar se cadastrar sem inserir o nome, logo o sistema envia uma mensagem informando que o usuário deve inserir seu nome.|
| **Pré-condições** | Inserir todos os dados, exceto o nome.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "fernandinho@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Preencher o campo confirmar senha com o valor "123"| |
| 4. Deixar o campo nome sem nenhum valor| |
| 5. Preencher o campo profissão com o valor "Surfista"| |
| 6. Pressionar o botão "Login"| 6. O sistema deve avisar que o usuário não informou o seu nome.|
***

## [TC011] – [Função novo button] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |O usuário pressiona a função "Novo Button escolhe o tamanho do button e é direcionado para a tela de edição|
| **Pré-condições** | possuir e-mail e senha cadastrados.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
***

## [TC012] – [Impressão com quantidade positiva] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário ao imprimir pode informar a quantidade com valores positivos|
| **Pré-condições** | possuir e-mail e senha cadastrados e button criado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o botão "Imprimir".| 7. abre uma tela contendo tamanhos de papel, quantidade de impressão.|
| 8. Inserir no campo quantidade, inserir o valor "6".| |
| 9. Pressionar o botão "Imprimir".| 9. gera um documento de impressão.|
***

## [TC013] – [Impressão com quantidade negativa] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário ao inserir valor negativo no campo quantidade de impressão, recebe mensagem de "Quantidade Inválida"|
| **Pré-condições** | possuir e-mail e senha cadastrados e button criado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o botão "Imprimir".| 7. abre uma tela contendo tamanhos de papel, quantidade de impressão.|
| 8. Inserir no campo quantidade o valor "-23".| o sistema deve informar "Quantidade Inválida", impossibilitando a impressão|
***

## [TC014] – [Impressão com quantidade nula] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário ao inserir valor nulo no campo quantidade de impressão, recebe mensagem de "Quantidade Inválida"|
| **Pré-condições** | possuir e-mail e senha cadastrados e button criado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o botão "Imprimir".| 7. abre uma tela contendo tamanhos de papel, quantidade de impressão.|
| 8. Inserir no campo quantidade o valor "0".| o sistema deve informar "Quantidade Inválida", impossibilitando a impressão|
***

## [TC015] – [Impressão com tamanho A6] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário ao imprimir pode informar a quantidade com valores positivos|
| **Pré-condições** | possuir e-mail e senha cadastrados e button criado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o botão "Imprimir".| 7. abre uma tela contendo tamanhos de papel, quantidade de impressão.|
| 8. Selecionar o tamanho de papel "A6".| |
| 9. Inserir no campo quantidade o valor "6".| |
| 10. Pressionar o botão "Imprimir".| 10. gera um documento de impressão.|
***

## [TC016] – [Alterar idioma] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário ao imprimir pode informar a quantidade com valores positivos|
| **Pré-condições** | possuir e-mail e senha cadastrados e button criado.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o menu pop-up "Português".| 7. abre uma lista com opções "Português", "English", "Espanol".|
| 8. Selecionar a opção "English".| 8. A página do sistema altera para o idioma Inglês. |
***

## [TC017] – [Inserir Imagem] 05/10/2017 às 18:00

### Dados
| | |
| --- |--- |
| **Descrição** |Verifica se o usuário pode inserir uma imagem do computador em um button.|
| **Pré-condições** | possuir e-mail e senha cadastrados e arquivo de imagem no computador.|

### Procedimento

| Procedimento | Verificação |
| --- |--- |
| 1. Preencher o campo e-mail com o valor "brian.roller@hotmail.com"| |
| 2. Preencher o campo senha com o valor "123"| |
| 3. Pressionar o botão "Login"| 3. O usuário deve acessar o sistema e receber a mensagem "Olá Brian".|
| 4. Clicar no banner " Experimentar o sistema".| 4. o usuário é direcionado para a tela de Criação.|
| 5. Pressionar o botão "Novo Button".| 5. o usuário visualiza tamanhos de buttons.|
| 6. Pressionar o botão "Redondo-45mm".| 6. o usuário é direcionado para tela de edição que contém as ferramentas de edição.|
| 7. Pressionar o botão "Adicionar imagem".| 7. abre uma lista com opções "Buscar na web", "Seu computador", "Galeria".|
| 8. Selecionar a opção "Seu computador".| 8. abre uma janela para selecionar arquivo.|
| 9. Pressionar o botão "Selecionar arquivo".| 9. abre uma janela  do windows para  procurar o arquivo.|
| 10. Selecione a imagem e clique em abrir.|10. o usuário visualiza a imagem selecionada |
|11. Pressionar o botão "Inserir Imagem".|11. a imagem é inserida dentro do button .|
***


