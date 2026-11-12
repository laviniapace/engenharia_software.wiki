## Diagrama de caso de uso

Diagrama de caso de uso
<img width="600" height="500" alt="casos-de-uso-biblioteca-digital" src="https://github.com/user-attachments/assets/925d80a4-ccbb-4d9d-9395-52a6520b229d" />




## Especificação de Caso de Uso: Adicionar comentário

**Autor:** usuario

**Descrição:** Permite que o usuário registre um comentário em uma obra da biblioteca digital.

**Ator principal:** Usuário

**Pré-condições:**
- O usuário está autenticado no sistema.
- A obra está cadastrada na biblioteca digital.

**Pós-condições:**
- O comentário fica registrado e visível na página da obra.

### Fluxo principal
1. O usuário seleciona uma obra.
2. O sistema exibe os detalhes e os comentários da obra.
3. O usuário escreve o comentário e solicita a publicação.
4. O sistema valida o texto do comentário.
5. O sistema registra o comentário com o nome do usuário e a data.
6. O sistema exibe o comentário publicado na página da obra.

### Fluxos alternativos
 **Usuário cancela o comentário **
1. O usuário desiste de publicar.
2. O sistema descarta o texto e mantém a página da obra como estava.

### Fluxos de exceção
**Comentário vazio**
1. O sistema informa que o comentário não pode ser vazio.
2. O caso de uso retorna ao passo 3.

**Comentário acima do limite de caracteres**
1. O sistema informa o limite máximo permitido.
2. O caso de uso retorna ao passo 3.

### Regras de negócio
- Apenas usuários autenticados podem comentar.
- O comentário deve ter entre 1 e 500 caracteres.