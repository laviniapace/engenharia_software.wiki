TG1 — Modelo de Caso de Uso

Biblioteca Digital

1. Visão Geral

O sistema proposto consiste em uma Biblioteca Digital, cujo objetivo é permitir o gerenciamento e o acesso remoto a obras digitalizadas.

O sistema permitirá que bibliotecários realizem o gerenciamento das obras disponíveis no acervo, enquanto os usuários poderão consultar e acessar as obras de maneira simples e rápida.

Além das funcionalidades tradicionais de uma biblioteca, o sistema contará com recursos de Inteligência Artificial, permitindo a geração de resumos e questionários a partir de uma obra ou de um conjunto de obras.

Os principais critérios de qualidade do sistema são simplicidade, segurança, disponibilidade, usabilidade e desempenho.

---

 2. Problema / Oportunidade

A digitalização de acervos permite ampliar o acesso às obras de uma biblioteca, possibilitando que pessoas de diferentes locais possam consultar e consumir seus conteúdos remotamente.

Entretanto, é necessário um sistema que permita organizar, gerenciar e disponibilizar essas obras de maneira adequada.

A Biblioteca Digital busca solucionar esse problema oferecendo uma plataforma para gerenciamento do acervo e acesso às obras digitalizadas.

---
 3. Objetivo do Sistema

O objetivo da Biblioteca Digital é disponibilizar um sistema que permita:

- Cadastrar obras;
- Atualizar informações das obras;
- Remover obras;
- Consultar obras;
- Visualizar obras;
- Ler obras digitalizadas;
- Salvar obras;
- Adicionar comentários;
- Gerar resumos utilizando Inteligência Artificial;
- Gerar questionários utilizando Inteligência Artificial.



 4. Atores do Sistema

 4.1 Usuário

O usuário é a pessoa que utiliza a Biblioteca Digital para consultar e consumir as obras disponíveis.

O usuário poderá:

- Consultar obras;
- Visualizar informações das obras;
- Ler obras;
- Salvar obras;
- Adicionar comentários;
- Gerar resumos utilizando IA;
- Gerar questionários utilizando IA.

 4.2 Bibliotecário

O bibliotecário é responsável pelo gerenciamento do acervo da Biblioteca Digital.

O bibliotecário poderá:

- Cadastrar obras;
- Atualizar obras;
- Remover obras;
- Consultar obras.

### 4.3 Sistema de Inteligência Artificial

O Sistema de IA representa um serviço externo utilizado pela Biblioteca Digital para realizar funcionalidades relacionadas à Inteligência Artificial.

Ele será utilizado para:

- Gerar resumos;
- Gerar questionários sobre uma obra ou conjunto de obras.



5. Diagrama de Caso de Uso

O diagrama apresenta os principais atores que interagem com a Biblioteca Digital e as funcionalidades disponibilizadas pelo sistema.


<img width="1536" height="1024" alt="7838f7d1-9469-4d60-b0b1-56cd030530ec" src="https://github.com/user-attachments/assets/8f918da9-2d9c-43e2-8127-897ddd7c441f" />





#6. Especificação de Caso de Uso

## 6.1 Consultar Obras

**Responsável:** Lavínia Neves Pace Gonçalves

### Identificação

**Nome do caso de uso:** Consultar Obras

**Ator principal:** Usuário

Atores secundários:** Bibliotecário

Objetivo:** Permitir que o usuário encontre obras disponíveis no acervo da Biblioteca Digital.

Pré-condições

- O sistema deve estar disponível.
- O acervo deve possuir obras cadastradas.
- O usuário deve conseguir acessar a área de consulta de obras.

 Pós-condições

- O sistema apresenta ao usuário as obras correspondentes aos critérios de pesquisa informados.

 Fluxo Principal

1. O usuário acessa a Biblioteca Digital.
2. O sistema apresenta a opção de consulta de obras.
3. O usuário informa um critério de pesquisa.
4. O critério pode ser o título, autor ou palavra-chave.
5. O usuário solicita a pesquisa.
6. O sistema consulta as obras cadastradas no acervo.
7. O sistema identifica as obras correspondentes ao critério informado.
8. O sistema apresenta os resultados da pesquisa.
9. O usuário seleciona uma das obras encontradas.
10. O sistema apresenta as informações da obra selecionada.

 Fluxos Alternativos

 FA01 — Nenhuma obra encontrada

1. O usuário realiza uma pesquisa.
2. O sistema verifica o acervo.
3. Nenhuma obra corresponde aos critérios informados.
4. O sistema informa ao usuário que nenhuma obra foi encontrada.
5. O usuário pode realizar uma nova pesquisa.

 FA02 — Critério de pesquisa não informado

1. O usuário acessa a área de consulta.
2. O usuário tenta realizar a pesquisa sem informar nenhum critério.
3. O sistema solicita que um critério de pesquisa seja informado.
4. O usuário informa o critério.
5. O sistema realiza a pesquisa.
 Regras de Negócio

- Somente obras cadastradas no acervo podem ser apresentadas nos resultados.
- A pesquisa deve considerar as informações cadastradas para cada obra.
- Os resultados devem apresentar informações suficientes para que o usuário identifique a obra.
- O sistema deve permitir que o usuário realize uma nova pesquisa caso não encontre a obra desejada.

---

7. Requisitos de Qualidade

simplicidade

As funcionalidades devem ser apresentadas de forma clara, permitindo que o usuário utilize o sistema sem dificuldades.

Usabilidade

O usuário deve conseguir consultar e acessar as obras de maneira simples e rápida.

 Segurança

As informações dos usuários e das obras devem ser protegidas contra acessos não autorizados.

 Disponibilidade

O sistema deve estar disponível para permitir o acesso remoto às obras.

 Desempenho

As consultas ao acervo devem retornar os resultados em um tempo adequado.

---

# 8. Considerações Finais

O modelo de casos de uso apresentado representa as principais interações entre os usuários, bibliotecários e o Sistema de Inteligência Artificial com a Biblioteca Digital.

O sistema tem como objetivo facilitar o gerenciamento do acervo e ampliar o acesso às obras digitalizadas.

A especificação do caso de uso "Consultar Obras" detalha uma das principais funcionalidades do sistema, apresentando seu ator, objetivo, pré-condições, pós-condições, fluxo principal, fluxos alternativos e regras de negócio.

---

# 9. Integrantes

| Integrante | Caso de Uso Especificado |
|---|---|
| Lavínia Neves Pace Gonçalves | Consultar Obras |
| Integrante 2 | A definir |
| Integrante 3 | A definir |
| Integrante 4 | A definir |