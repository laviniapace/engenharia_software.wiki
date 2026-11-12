# Especificação de Requisitos de Software

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|---|---|---|---|
| Minuta da concepção | 12/11/2026 | Primeira minuta. A ser refinada, principalmente durante o levantamento de requisitos com o cliente. | Lavínia |

## 1. Introdução

### 1.1. Propósito e escopo do produto

O produto é a Biblioteca Digital, um sistema de gerenciamento de obras virtual. Seu propósito é permitir que leitores de diferentes partes do mundo acessem remotamente as obras digitalizadas de uma biblioteca, tornando o acesso democrático e de baixo custo.

O escopo inclui o gerenciamento do acervo pelos bibliotecários (inclusão de obras digitalizadas, atualização, remoção e consulta) e o uso do acervo pelos usuários (consulta, leitura, salvamento de livros, comentários, resumo de obras com IA e geração de questionários com IA). O processo físico de digitalização das obras não faz parte do sistema: ele recebe o arquivo já digitalizado.

## 2. Descrição Geral

### 2.1. Perspectiva do produto

A digitalização de acervos é um movimento que vem ganhando força com a democratização do acesso às ferramentas de digitalização. Além de digitalizar, é necessário um sistema que possibilite o gerenciamento das obras. A Biblioteca Digital é um produto novo e personalizado, desenvolvido para atender a essa necessidade. É um sistema independente, que não faz parte de um pacote de produtos.

### 2.2. Funções do produto

- Incluir obra digitalizada, atualizar obra e remover obra (bibliotecário).
- Consultar obras.
- Ler obra.
- Salvar livro.
- Adicionar comentário em uma obra.
- Resumir obra utilizando IA.
- Gerar questionário de um livro ou de um conjunto de livros utilizando IA.

### 2.3. Usuários e características de uso

- **Usuário:** estudantes, pesquisadores e público em geral que desejam acessar e consumir o conteúdo das obras da biblioteca. Pode consultar, ler, salvar e comentar obras, além de solicitar resumos e questionários gerados por IA.
- **Bibliotecário:** responsável pelo acervo. É um tipo de usuário com permissões adicionais: além de tudo o que o usuário faz, pode incluir, atualizar e remover obras.

### 2.4. Ambiente Operacional

O sistema deve funcionar como uma aplicação web, acessada por navegadores atuais (como Chrome, Firefox, Edge e Safari) em computadores, tablets e smartphones com acesso à internet, independentemente do sistema operacional.

## 3. Requisitos de interface externa

### 3.1. Interface de usuário

Busca e lista de obras, página de detalhes da obra (com comentários e as ações de ler, salvar, comentar e resumir), tela de leitura, lista de livros salvos, tela de geração de questionário e área do bibliotecário para cadastro e manutenção das obras.

### 3.2. Interface de hardware

O sistema não exige hardware específico. É acessado por computadores, tablets e smartphones. A digitalização das obras é feita com equipamento externo (scanner), e o sistema recebe apenas o arquivo digital resultante, enviado pelo bibliotecário.

### 3.3. Interface de software

- Banco de dados para armazenar usuários, obras, comentários, resumos e questionários.
- Armazenamento de arquivos para as obras digitalizadas.
- API de um serviço de IA, utilizada para gerar os resumos e os questionários.

### 3.4. Interface de comunicação

O acesso ao sistema é feito por navegador web, com comunicação pelo protocolo HTTPS. A comunicação com o serviço de IA também ocorre por meio de API sobre HTTPS.

## 4. Recursos do sistema

### 4.1. Gerenciar obras

**4.1.1. Descrição e prioridade**

Permite ao bibliotecário incluir obras digitalizadas, atualizar seus dados e removê-las do acervo. Sem esse recurso não há acervo disponível. Prioridade: alta.

**4.1.2. Sequência de Estímulo/Resposta**

1. O bibliotecário solicita a inclusão de uma obra; o sistema exibe o formulário de cadastro.
2. O bibliotecário informa os dados (título, autor, ano) e envia o arquivo digitalizado; o sistema confirma a inclusão.
3. Para atualizar ou remover, o bibliotecário busca a obra; o sistema exibe a lista de obras.
4. O bibliotecário altera os dados da obra selecionada; o sistema confirma a atualização.
5. O bibliotecário solicita a remoção; o sistema pede confirmação e, após confirmada, informa que a obra foi removida.

**4.1.3. Requisitos funcionais**

- REQ-1: O sistema deve permitir ao bibliotecário incluir uma obra informando título, autor, ano e arquivo digitalizado.
- REQ-2: O sistema deve permitir ao bibliotecário atualizar os dados de uma obra cadastrada.
- REQ-3: O sistema deve permitir ao bibliotecário remover uma obra, mediante confirmação.
- REQ-4: Apenas bibliotecários devem ter acesso às funções de inclusão, atualização e remoção.

### 4.2. Consultar e ler obras

**4.2.1. Descrição e prioridade**

Permite buscar obras no acervo, ver seus detalhes e ler o conteúdo digitalizado. É a função central para o usuário. Prioridade: alta.

**4.2.2. Sequência de Estímulo/Resposta**

1. O usuário busca obras por um termo; o sistema exibe a lista de obras.
2. O usuário seleciona uma obra; o sistema exibe os detalhes da obra.
3. O usuário abre a leitura; o sistema exibe o conteúdo da obra.
4. O usuário muda de página; o sistema exibe a página solicitada.

**4.2.3. Requisitos funcionais**

- REQ-5: O sistema deve permitir a busca de obras por termo (como título ou autor).
- REQ-6: O sistema deve exibir os detalhes da obra selecionada.
- REQ-7: O sistema deve exibir o conteúdo digitalizado da obra para leitura.
- REQ-8: O sistema deve permitir a navegação entre as páginas da obra.

### 4.3. Salvar livro

**4.3.1. Descrição e prioridade**

Permite ao usuário guardar obras em sua lista pessoal para acessá-las depois com facilidade. Prioridade: média.

**4.3.2. Sequência de Estímulo/Resposta**

1. O usuário seleciona uma obra; o sistema exibe os detalhes da obra.
2. O usuário solicita salvar o livro; o sistema confirma que o livro foi salvo.

**4.3.3. Requisitos funcionais**

- REQ-9: O sistema deve permitir ao usuário salvar uma obra em sua lista pessoal.
- REQ-10: O sistema deve exibir ao usuário a lista de livros salvos.

### 4.4. Adicionar comentário

**4.4.1. Descrição e prioridade**

Permite que o usuário registre um comentário em uma obra da biblioteca digital. Prioridade: média.

**4.4.2. Sequência de Estímulo/Resposta**

1. O usuário seleciona uma obra; o sistema exibe os detalhes e os comentários da obra.
2. O usuário escreve o comentário e solicita a publicação; o sistema valida o texto.
3. O sistema registra o comentário com o nome do usuário e a data e o exibe na página da obra.
4. Se o comentário estiver vazio ou acima do limite de caracteres, o sistema informa o problema e o usuário pode corrigir.

**4.4.3. Requisitos funcionais**

- REQ-11: O sistema deve permitir que apenas usuários autenticados adicionem comentários.
- REQ-12: O sistema deve validar que o comentário tem entre 1 e 500 caracteres.
- REQ-13: O sistema deve registrar o comentário com o nome do usuário e a data.
- REQ-14: O sistema deve exibir os comentários na página da obra.

### 4.5. Resumir obra com IA

**4.5.1. Descrição e prioridade**

Permite ao usuário obter um resumo de uma obra gerado por IA, facilitando o estudo e a escolha de leituras. Prioridade: média.

**4.5.2. Sequência de Estímulo/Resposta**

1. O usuário seleciona uma obra; o sistema exibe os detalhes da obra.
2. O usuário solicita o resumo; o sistema gera o resumo com o serviço de IA e o exibe.

**4.5.3. Requisitos funcionais**

- REQ-15: O sistema deve permitir ao usuário solicitar o resumo de uma obra.
- REQ-16: O sistema deve gerar o resumo utilizando o serviço de IA e exibi-lo ao usuário.

### 4.6. Gerar questionário com IA

**4.6.1. Descrição e prioridade**

Permite ao usuário gerar um questionário sobre um livro ou um conjunto de livros utilizando IA. Prioridade: média.

**4.6.2. Sequência de Estímulo/Resposta**

1. O usuário seleciona uma ou mais obras; o sistema exibe as obras selecionadas.
2. O usuário informa a quantidade de questões e solicita a geração; o sistema gera o questionário com o serviço de IA e o exibe.

**4.6.3. Requisitos funcionais**

- REQ-17: O sistema deve permitir ao usuário selecionar uma ou mais obras para o questionário.
- REQ-18: O sistema deve permitir ao usuário informar a quantidade de questões.
- REQ-19: O sistema deve gerar o questionário utilizando o serviço de IA e exibi-lo ao usuário.

## 5. Requisitos não-funcionais

- **Usabilidade:** a simplicidade é o principal critério de qualidade. As funções devem estar disponíveis ao usuário de forma fácil e rápida.
- **Segurança:** as informações devem ser protegidas. O acesso exige autenticação, as funções de gerenciamento são restritas aos bibliotecários e a comunicação usa HTTPS.
- **Disponibilidade:** as obras e demais informações devem estar disponíveis para acesso remoto a qualquer momento.
- **Desempenho:** consultas e abertura de obras devem responder rapidamente, sem prejudicar a experiência de uso.

## 6. Modelos de análise

Durante a engenharia de requisitos foram elaborados os modelos abaixo, disponíveis nas páginas desta Wiki:

- Diagrama de caso de uso: [[Caso de uso]]
- Modelo de domínio: [[Modelo de dominio]]
- Diagrama de sequência do sistema: [[Diagrama de sequência do sistema]]