# Especificação de funcionalidades

## Gerais
### ToolBar
Em todas as páginas deverá conter o elemento toolbar, exceto a página de login, composta dos seguintes campos: 
* Acesso ao perfil
* Acesso ao mural
* Acesso a ocorrência (s)

## Mural
###  Visualizar mural de notícias
A visualização do mural de noticias será exibida/dividida em cards, no qual contem os seguintes campos:
* Foto (centralizado)
* Título de notícias (centralizado e posicionado abaixo da foto)
* Descrição (no máximo 3 linhas e alinhamento justificado)

### Visualizar detalhes de uma notícia
A visualização de uma notícia específica será feita em uma nova activity, na qual deverá conter os seguintes campos: 
* Foto
* Título de notícias (centralizado e posicionado no início da página)
* Descrição 
## Perfil
### Consulta implícita cadastro do usuário [EF01]
A aba "Perfil" exibe um formulário, não editável, com os seguintes dados do usuário:
* Nome (Máscara padrão)
* CPF (Máscara personalizável seguindo o padrão XXX.XXX.XXX-XX)
* Telefone (Máscara personalizável seguindo o padrão (XX) XXXXX-XXXX)
* Email (Máscara padrão)
* Usuário (Máscara padrão)
* Senha (Máscara padrão)
### Editar perfil 
A acitivity de edição do perfil será composta pelos mesmo campos de [EF01].
### Criar perfil
A acitivity de cadastro de perfil do usuário do sistema será erá composta pelos mesmo campos de [EF01].
### Ocorrência
### Visualizar minhas ocorrências
Essa acitivity terá sua exibição em cards, no qual contem os seguintes campos:
* Id da ocorrência
* Descrição (no máximo 2 linhas e alinhamento justificado)
* Status 
  - Aberto 
  - Fechado
  - Pendente 
Nessa mesma acitivity conterá uma toolBar na parte superior com o ícone "+".
### Cadastrar ocorrência
Nessa acitivity deverá possuir um formulário com todos campos de preenchimentos obrigatórios, que são:
* Categoria
  - Solicitação de visita
  - Solicitação de intervenção
  - Denuncia em espaço público
  - Denuncia em espaço privado
* Descrição (texto livre com no máximo 280 caracteres)
* Localização (Usando GPS)
* Botão enviar (centralizado na acitivity)



